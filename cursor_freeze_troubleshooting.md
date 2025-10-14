# Cursor Freezing Issue - Troubleshooting Guide

## Problem Description
Cursor IDE is causing complete system freezes that require hard power-off/restart when launched.

## System Analysis Results
- **OS**: Ubuntu 25.04 (Plucky Puffin)
- **Kernel**: Linux 6.1.147
- **Memory**: 16GB RAM, no swap configured
- **CPU**: Intel Xeon 4-core processor
- **Environment**: Virtualized (KVM)
- **Graphics**: No dedicated GPU detected

## Root Cause Analysis

System freezes when launching applications are typically caused by:

1. **Graphics/GPU Issues** - Most common cause
2. **Memory/Resource Exhaustion**
3. **Hardware Acceleration Problems**
4. **Electron App Issues** (Cursor is Electron-based)
5. **Driver Conflicts**

## Immediate Solutions

### 1. Launch Cursor with Safe Graphics Mode
```bash
# Try launching with software rendering
cursor --disable-gpu --disable-hardware-acceleration --disable-gpu-sandbox

# Alternative flags to try
cursor --no-sandbox --disable-dev-shm-usage --disable-extensions
```

### 2. Check and Install Graphics Drivers
```bash
# Check current graphics setup
lspci | grep -i vga
glxinfo | grep "OpenGL renderer"

# Install mesa drivers (for integrated graphics)
sudo apt update
sudo apt install mesa-utils mesa-vulkan-drivers

# For NVIDIA (if present)
sudo apt install nvidia-driver-535 nvidia-settings

# For AMD (if present)
sudo apt install mesa-vulkan-drivers xserver-xorg-video-amdgpu
```

### 3. Increase System Resources
```bash
# Add swap space (helps prevent OOM crashes)
sudo fallocate -l 4G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile

# Make permanent
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

### 4. Configure Cursor Settings
Create/edit `~/.config/Cursor/User/settings.json`:
```json
{
    "window.titleBarStyle": "native",
    "editor.renderWhitespace": "none",
    "editor.minimap.enabled": false,
    "extensions.autoUpdate": false,
    "telemetry.enableTelemetry": false,
    "workbench.enableExperiments": false,
    "gpu.enabled": false
}
```

### 5. System Monitoring Setup
```bash
# Monitor system resources while launching Cursor
# Run in separate terminal before launching Cursor
watch -n 1 'free -h && echo "--- CPU ---" && top -bn1 | head -5'

# Check for kernel messages
sudo dmesg -w
```

## Advanced Troubleshooting

### 1. Clean Installation
```bash
# Remove existing Cursor completely
rm -rf ~/.config/Cursor
rm -rf ~/.cache/cursor*
sudo apt remove cursor # if installed via apt

# Download fresh copy from cursor.sh
wget -O cursor.deb https://downloader.cursor.sh/linux/appImage/x64
sudo dpkg -i cursor.deb
```

### 2. System Limits Configuration
Add to `/etc/security/limits.conf`:
```
* soft nofile 65536
* hard nofile 65536
* soft nproc 32768
* hard nproc 32768
```

### 3. Kernel Parameters
Add to `/etc/default/grub` in `GRUB_CMDLINE_LINUX_DEFAULT`:
```
intel_idle.max_cstate=1 processor.max_cstate=1 idle=poll
```
Then run: `sudo update-grub`

### 4. Alternative Launch Methods
```bash
# Launch in debug mode
cursor --verbose --log-level=debug

# Launch with minimal extensions
cursor --disable-extensions --disable-gpu

# Launch in safe mode
cursor --safe-mode
```

## Prevention Strategies

1. **Regular Updates**: Keep system and drivers updated
2. **Resource Monitoring**: Use `htop` or `system-monitor` to watch resources
3. **Gradual Loading**: Open projects incrementally, not all at once
4. **Extension Management**: Disable unnecessary extensions
5. **Hardware Check**: Run `memtest86+` to check RAM integrity

## Emergency Recovery

If system freezes:
1. Try `Ctrl+Alt+F1` to switch to TTY
2. Try `Alt+SysRq+REISUB` for safe reboot
3. SSH from another machine if available
4. Hard reset as last resort

## Monitoring Commands

```bash
# Before launching Cursor, run these in separate terminals:
# Terminal 1: Memory monitoring
watch -n 1 'cat /proc/meminfo | grep -E "(MemTotal|MemAvailable|MemFree)"'

# Terminal 2: CPU monitoring  
watch -n 1 'cat /proc/loadavg'

# Terminal 3: Kernel messages
sudo dmesg -w

# Terminal 4: Process monitoring
watch -n 1 'ps aux --sort=-%cpu | head -10'
```

## Next Steps

1. Try launching Cursor with `--disable-gpu` flag first
2. If that works, the issue is graphics-related
3. Install appropriate graphics drivers
4. Gradually remove launch flags to identify the specific cause
5. Monitor system resources during launch

## When to Seek Further Help

Contact support if:
- Issue persists after trying all solutions
- System freezes with other Electron apps (VS Code, Discord, etc.)
- Hardware tests reveal problems
- Issue started after specific system changes

Remember to backup important data before making system changes.