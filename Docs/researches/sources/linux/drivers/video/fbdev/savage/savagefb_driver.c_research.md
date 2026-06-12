# Research: sources/linux/drivers/video/fbdev/savage/savagefb_driver.c

## Purpose
`savagefb_driver.c` is the main PCI fbdev driver for S3 Savage-family graphics adapters. It owns PCI probing/removal, MMIO and framebuffer mapping, chipset and VRAM detection, VGA/Savage register save/restore, mode validation and programming, colormap handling, panning, blanking, optional DDC-driven mode selection, optional acceleration integration, and suspend/resume.

## Important APIs and Data Structures
- `struct savagefb_par` from `savagefb.h` is the driver-private state used throughout probe, mode setting, acceleration, DDC, and PM.
- `struct savage_reg` stores both standard VGA and extended Savage registers for default-state capture and programmed mode state.
- `savagefb_ops` is the fbdev callback table, with optional accelerated drawing callbacks when `CONFIG_FB_SAVAGE_ACCEL` is enabled.
- `savagefb_devices` maps PCI IDs to fb acceleration constants, which `savage_init_fb_info()` converts into chipset families and human-readable names.
- `savagefb_var800x600x8` is the built-in fallback startup mode.
- Wait function pointers (`savage3D_waitidle`, `savage4_waitfifo`, `savage2000_waitidle`, etc., defined in this file outside the sampled excerpts) abstract engine synchronization differences.

## Control Flow
- Module init honors `fb_modesetting_disabled("savagefb")`, parses `mode_option`, and registers the PCI driver.
- `savagefb_probe()` removes conflicting apertures, allocates `fb_info`, enables PCI, requests regions, initializes fb/private state, maps MMIO, initializes hardware and detects VRAM/MCLK/display type/panel size, maps video memory, optionally registers DDC and reads EDID, chooses an initial mode, maximizes virtual Y, validates the mode, sets fixed info, logs timing, registers the framebuffer, and stores PCI driver data.
- `savage_init_hw()` unlocks VGA/Savage extended registers, detects VRAM from chip-specific configuration bits, resets graphics/memory engines, computes current MCLK, detects DVI/LCD/panel dimensions, captures default registers, and reserves command overflow buffer space.
- `savagefb_check_var()` accepts 8/16/32 bpp, assigns bitfields, validates against monitor specs/modelist when available, limits modes to active panel size, and clamps virtual resolution to available VRAM.
- `savagefb_decode_var()` converts fb timings into `xtimings`, initializes generic VGA registers, computes CR67/depth bits, calculates DCLK/MCLK PLL values, fills extended CRTC/sequencer/MMPR registers, and records depth/virtual width.
- `savagefb_set_par()` decodes the mode, selects DAC speed limits, writes registers through `savagefb_set_par_int()`, restores cmap, updates fix info, and sets acceleration clipping when present.
- Open/release save and restore original VGA/Savage state on first open/final release. Suspend blanks and restores default registers unless freezing; resume re-enables MMIO, reinitializes hardware, reapplies mode, and unblanks.

## Dependencies
- Depends on PCI, fbdev core, aperture conflict removal, console locking, VGA/MMIO helper accessors from `savagefb.h`, write-combining APIs, optional I2C/DDC support, and optional acceleration support.
- Uses EDID/modelist helpers when `CONFIG_FB_SAVAGE_I2C` is enabled.
- Uses Kbuild composition from the local Makefile to include optional support files.

## Integration Points
- Registers PCI driver `savagefb` and exposes matched devices through `MODULE_DEVICE_TABLE`.
- Shares private state and helper prototypes with `savagefb.h`, `savagefb-i2c.c`, and `savagefb_accel.c`.
- Interacts with fbcon through fbdev callbacks, default cfb drawing or accelerated BCI operations, cmap updates, panning, and blanking.
- Cooperates with other graphics drivers via aperture conflict removal before mapping BARs.

## Risks
- Register programming is large, hardware-specific, and partially inherited from XFree86; comments note known bugs, unvalidated clock checks, and special-case workarounds.
- The error path calls `fb_alloc_cmap(&info->cmap, 0, 0)` instead of the more typical deallocation helper, which is unusual and worth review.
- `savage_disable_mmio()` appears to set the same enable bit for newer chips rather than clearing it, which may be intentional historical behavior or a latent bug.
- The `video_len < 0` check follows a function that returns byte counts and comments that it cannot be negative.
- Probe and mode validation may silently clamp requested resolution instead of returning `-EINVAL`, which can surprise userspace.
- Hardware acceleration relies on clipping and FIFO setup matching mode state.

## Test and Build Signals
- Build should be tested with `CONFIG_FB_SAVAGE` alone and with I2C/acceleration combinations.
- Probe logs should show MMIO/framebuffer mappings, detected VRAM, MCLK, chosen mode, and successful `fb: S3 <id> frame buffer device`.
- Runtime testing should cover EDID and default mode selection, mode changes at 8/16/32 bpp, panning, blanking on CRT/LCD/DFP, open/release VGA restore, accelerated drawing, suspend/resume/hibernate/freeze paths, and removal cleanup.
