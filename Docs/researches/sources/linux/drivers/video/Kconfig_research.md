# Research: sources/linux/drivers/video/Kconfig

## Purpose
This Kconfig file is the top-level graphics/video configuration menu. It defines core video helper symbols and includes subordinate configuration trees for auxdisplay, AGP, VGA arbitration, GPU/DRM, fbdev, backlight/LCD, console, logo, and trace support.

## Important APIs and Data Structures
The important configuration symbols are `APERTURE_HELPERS`, `SCREEN_INFO`, `STI_CORE`, `VIDEO`, `HAVE_FB_ATMEL`, `VGASTATE`, `VIDEOMODE_HELPERS`, `HDMI`, and `FIRMWARE_EDID`. It also contains menu boundaries such as `menu "Graphics support"` and `menu "Frame buffer Devices"` and conditional blocks around `HAS_IOMEM`, `VT`, and `FB_CORE || SGI_NEWPORT_CONSOLE`.

## Control Flow
Kconfig evaluation enters the graphics menu, declares base symbols, sources related Kconfig files, then conditionally exposes memory-mapped graphics components under `HAS_IOMEM`. Framebuffer and backlight options are nested below the same I/O memory guard. Firmware EDID remains outside that guard but depends on EFI generic stub or x86. Console and logo menus are included only when terminal/framebuffer support requires them.

## Dependencies
The file depends on other Kconfig files in `drivers/auxdisplay`, `drivers/char/agp`, `drivers/gpu`, `drivers/gpu/drm`, `drivers/video/fbdev`, `drivers/video/backlight`, `drivers/video/console`, `drivers/video/logo`, and `drivers/gpu/trace`. Architecture and subsystem symbols such as `PARISC`, `HAS_IOMEM`, `EFI_GENERIC_STUB`, `X86`, `VT`, `FB_CORE`, and `SGI_NEWPORT_CONSOLE` shape visibility.

## Integration Points
Symbols declared here drive object selection in `drivers/video/Makefile` and enable helper APIs such as aperture handoff, screen info, videomode conversion, HDMI helpers, and firmware EDID access. The `source` statements connect video configuration to DRM, fbdev, and backlight driver families.

## Risks
The main risks are configuration visibility errors: helper symbols are mostly hidden bools, so missing selects can silently omit required objects. Moving source statements across `HAS_IOMEM` or console guards could expose drivers on unsupported architectures or hide needed build options.

## Test and Build Signals
Signals are `oldconfig`/`menuconfig` visibility, allmodconfig coverage for sourced submenus, and successful object inclusion for `CONFIG_APERTURE_HELPERS`, `CONFIG_VIDEOMODE_HELPERS`, `CONFIG_FIRMWARE_EDID`, and backlight/fbdev selections.
