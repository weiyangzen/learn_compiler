# Research: sources/linux/drivers/video/fbdev/s3c-fb.c

## Purpose
`s3c-fb.c` is the fbdev platform driver for Samsung S3C/S3C64xx FIMD-style LCD controllers. It exposes one `fb_info` per configured hardware window, allocates DMA-backed framebuffer memory for each active platform-data window, programs LCD timing and window overlay registers, and handles blanking, panning, palette updates, VSYNC waits, and system/runtime power management.

## Important APIs and Data Structures
- `struct s3c_fb_variant`, `struct s3c_fb_win_variant`, and `struct s3c_fb_driverdata` describe SoC-specific register layout, feature flags, window count, palette offsets, OSD register shape, and valid bpp values.
- `struct s3c_fb` stores global controller state: clocks, MMIO base, platform data, enabled-window bitmask, IRQ metadata, and a wait queue/count pair for VSYNC.
- `struct s3c_fb_win` is per-framebuffer state with the window index, `fb_info`, platform window data, palette bitfields, palette shadow buffer, and pseudo-palette.
- `s3c_fb_ops` wires fbdev callbacks for `fb_check_var`, `fb_set_par`, `fb_blank`, `fb_setcolreg`, `fb_pan_display`, and `fb_ioctl`, with default iomem read/write/draw helpers.
- Platform IDs `s3c-fb` and `s3c2443-fb` select embedded `s3c_fb_driverdata` tables.

## Control Flow
- Probe validates platform data, enables `lcd` and optional `sclk_fimd` clocks, maps the controller registers, requests the IRQ, initializes GPIO/output polarity via platform data, clears all windows, programs RGB timing, and then calls `s3c_fb_probe_win()` for every configured window.
- Window probe allocates `fb_info` plus palette storage, allocates write-combined DMA framebuffer memory, derives an initial mode from platform timing/window data, validates it, allocates a cmap, calls `s3c_fb_set_par()`, and registers the framebuffer.
- `s3c_fb_check_var()` normalizes virtual resolution, validates bpp against the window variant, assigns channel bitfields for supported packed formats, and rejects modes that exceed allocated memory.
- `s3c_fb_set_par()` runtime-resumes the controller, shadow-protects the target window, disables it, writes buffer start/end/stride, OSD bounds, alpha/size, WINCON format bits, color-key registers, blend alpha width, and then unprotects the shadow registers.
- Blank and pan paths manipulate window enable/output state and buffer start registers. VSYNC ioctl handling enables the interrupt, waits up to `VSYNC_TIMEOUT_MSEC`, and disables the IRQ after wait completion.
- Suspend blanks all windows and gates clocks; resume re-enables clocks, reapplies GPIO/timing/key registers, clears windows, and reruns `set_par` for each registered window. Runtime PM only gates/restores clocks and minimal platform output state.

## Dependencies
- Uses fbdev core, `dma_alloc_wc()`/`dma_free_wc()`, platform device resources, Linux clock framework, runtime PM, wait queues, IRQs, and Samsung FIMD register definitions from `<video/samsung_fimd.h>`.
- Requires platform data from `<linux/platform_data/video_s3c.h>`, including window descriptions, video timing, GPIO setup callback, and `vidcon1` polarity/configuration.
- Relies on hardware register layout constants and feature differences encoded in the local variant tables.

## Integration Points
- Registers as a `platform_driver` named `s3c-fb` with platform ID matching rather than device tree matching in this file.
- Exposes `/dev/fb*` devices for configured hardware windows through fbdev registration.
- Integrates VSYNC wait through `FBIO_WAITFORVSYNC` in the fb ioctl callback.
- Cooperates with console/fbcon via fbdev callbacks and color map/pseudo-palette handling.
- Runtime/system PM hooks are attached through `dev_pm_ops`.

## Risks
- The driver assumes valid platform data; missing or bad timing/window values can produce invalid register programming or allocation sizes.
- Window probe error paths can return after partial allocation before all resources are registered; correctness depends on later release paths and devm-managed parent resources.
- Palette updates directly disconnect/reconnect palette RAM and are not synchronized to VSYNC despite comments about ideal behavior.
- Register programming contains many SoC-variant conditionals; incorrect feature flags can write wrong offsets.
- `pm_runtime_get_sync()` return values are not checked in several paths, so failed runtime resume can still lead to register access.

## Test and Build Signals
- Build coverage comes from enabling the Samsung S3C fbdev driver and relevant ARM platform data headers/register definitions.
- Probe-time signals include successful clock acquisition, MMIO mapping, IRQ request, window framebuffer registration, and absence of `failed to create window` or memory allocation errors.
- Runtime signals include successful mode validation through fbdev, framebuffer panning/blanking, palette updates, and `FBIO_WAITFORVSYNC` completing without timeout.
- Suspend/resume and runtime PM need hardware testing because correctness is mostly in register sequencing and clock gating.
