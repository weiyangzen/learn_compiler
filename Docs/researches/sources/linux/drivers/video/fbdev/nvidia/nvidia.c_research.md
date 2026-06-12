# Research: sources/linux/drivers/video/fbdev/nvidia/nvidia.c

## Purpose
`nvidia.c` is the main PCI fbdev driver for NVIDIA chipsets. It owns module parameters, PCI probing/removal, framebuffer registration, fbdev operations, mode validation/programming orchestration, palette/cursor handling, blanking, panning, suspend/resume, and top-level resource management.

## Important APIs/Data Structures
The file defines the NVIDIA PCI ID table, `nvidiafb_fix`, `nvidiafb_default_var`, `nvidia_fb_ops`, `nvidiafb_driver`, and module parameters such as `flatpanel`, `fpdither`, `forceCRTC`, `hwcur`, `noaccel`, `noscale`, `paneltweak`, `vram`, `mode_option`, `bpp`, `reverse_i2c`, and `nomtrr`. Important functions include `nvidiafb_probe()`, `nvidiafb_remove()`, `nvidiafb_check_var()`, `nvidiafb_set_par()`, `nvidia_calc_regs()`, `nvidia_save_vga()`, `nvidia_write_regs()`, `nvidiafb_cursor()`, `nvidiafb_setcolreg()`, `nvidiafb_pan_display()`, `nvidiafb_blank()`, and PM callbacks.

## Control Flow
Initialization checks `fb_modesetting_disabled("nvidiafb")`, parses built-in options, and registers the PCI driver. Probe enables the device, maps MMIO BAR0, identifies chipset/architecture, removes conflicting apertures, allocates `fb_info`, requests PCI regions, sets user-requested display options in `par`, calls `NVCommonSetup()`, computes usable VRAM areas for framebuffer, scratch, cursor, and DMA, maps framebuffer memory write-combined, initializes fbdev metadata through `nvidia_set_fbinfo()`, saves VGA state, registers the framebuffer, and optionally initializes backlight. Mode setting flows through `nvidiafb_check_var()` for monitor, flat-panel, bpp, virtual size, and memory checks; `nvidiafb_set_par()` computes registers, blanks/offlines the screen as needed, writes VGA/extended state, resets acceleration, and updates display start. Removal unregisters framebuffer/backlight and releases mappings, I2C, regions, pixmap memory, and `fb_info`.

## Dependencies
The file depends on PCI, fbdev, aperture removal, console locking, backlight interfaces, VGA save/restore on x86, cfb/default IOMEM helpers, and all internal NVIDIA helpers declared in `nv_proto.h`. It assumes `NVCommonSetup()` has initialized register pointers and display information before mode programming.

## Integration Points
It is the hub for the NVIDIA driver: Kbuild links it with setup, hardware, acceleration, OF, optional I2C, and optional backlight objects. Users interact through module parameters, PCI binding, fbdev ioctls and drawing operations, blanking, pan display, cursor APIs, and power-management callbacks.

## Risks
The probe path has many resource stages, so cleanup ordering is important. `nvidiafb_remove()` unconditionally calls `nvidia_bl_exit(par)`, relying on the backlight helper/stub and device state to be safe. Mode validation modifies requested values, aligns virtual width to 64 pixels, and may cap flat-panel modes, which can surprise callers. Direct VGA/hardware state save and restore are architecture-sensitive, especially outside x86. Acceleration can lock up and relies on fallback state from `nv_accel.c`.

## Test/Build Signals
Build should cover `CONFIG_FB_NVIDIA` with optional I2C/backlight combinations and PM enabled. Runtime signals include chipset/device ID logs, display detection logs from setup, framebuffer registration logs, and backlight initialization logs. Validation should cover probe/remove, initial mode selection from EDID and `mode_option`, 8/16/32 bpp, flat panel scaling/dither options, panning, blanking DPMS modes, hardware cursor on/off, suspend/resume, and accelerated rendering with `noaccel` both disabled and enabled.
