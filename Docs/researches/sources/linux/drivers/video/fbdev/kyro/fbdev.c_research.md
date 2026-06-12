# Research: sources/linux/drivers/video/fbdev/kyro/fbdev.c

## Purpose

This is the fbdev and PCI front end for the STG4000/Kyro framebuffer driver. It owns PCI probe/remove, framebuffer registration, mode database selection, fbdev color and mode callbacks, overlay ioctls, MMIO/VRAM mapping, write-combining setup, and orchestration of the STG4000 helper modules.

## Important APIs/Data Structures

- `kyro_fix` and `kyro_var` define default fixed and variable fbdev state.
- `device_info_t deviceInfo` stores the mapped STG register pointer and global overlay allocation state.
- `kyro_modedb[]` contains supported VESA-like modes from 640x350 through 1920x1440.
- `struct kyrofb_info` is the per-fb private timing/palette state referenced through `info->par`.
- `kyrofb_ops` exposes check-var, set-par, setcolreg, and ioctl operations.

## Control Flow

Probe removes aperture conflicts, enables the PCI device, allocates `fb_info`, requests PCI regions, maps MMIO and framebuffer memory, optionally adds write-combining, configures panning/wrapping steps, stores fbops/fix/palette pointers, calls `SetCoreClockPLL()`, selects a mode through `fb_find_mode()`, allocates a colormap, sets the mode, clears framebuffer memory, registers the framebuffer, and stores PCI driver data.

Mode setting validates bpp and color bitfields in `kyrofb_check_var()`, derives Kyro timing fields in `kyrofb_set_par()`, calls `kyro_dev_video_mode_set()`, and updates line length. `kyro_dev_video_mode_set()` stops output, disables VGA, initializes RAMDAC, sets VTG timing, resets overlay registers, then restarts output.

Overlay ioctls create one overlay surface, set its viewport, and return overlay offset/stride values to user space.

## Dependencies

The file depends on PCI, aperture, fbdev, user-copy helpers, write-combining, `video/kyro.h`, `STG4000Reg.h`, and `STG4000Interface.h`.

## Integration Points

It is linked with STG4000 RAMDAC, VTG, overlay, and init-device helpers through the Kyro Makefile. User space reaches overlay features through `KYRO_IOCTL_*` commands defined by the Kyro video header.

## Risks

`deviceInfo` is global, so multiple Kyro cards would share overlay/MMIO state incorrectly. Overlay allocation is one-shot per mode and uses simple offset accounting. Probe error exits often collapse to `-EINVAL`, which can obscure the failing step. The driver validates only 16 and 32 bpp even though the mode database includes many timings.

## Test/Build Signals

Build signals include a successful `CONFIG_FB_KYRO` link. Runtime signals include framebuffer registration logs, visible default mode, working mode changes via fbdev, correct pseudo-palette colors for 16/32 bpp, successful overlay ioctl create/viewport calls, and clean removal that stops output and deletes write-combining.
