# Research: sources/linux/drivers/video/fbdev/pm2fb.c

## Purpose
`pm2fb.c` is a PCI fbdev driver for 3Dlabs Permedia2, Permedia2V, and TI TVP4020 devices. It maps MMIO and framebuffer BARs, validates and programs display modes, handles RAMDAC/PLL setup, provides accelerated rectangle/copy/image operations, supports hardware cursors, and registers the PCI framebuffer.

## Important APIs/Data Structures
- Module/boot options include `mode_option`/`mode`, `lowhsync`, `lowvsync`, `noaccel`, `hwcursor`, and `nomtrr`.
- `struct pm2fb_par` stores board type, mapped registers, memory clock, video-control state, stashed memory configuration registers, pseudo palette, and write-combine cookie.
- `pm2fb_fix` and `pm2fb_var` provide default fixed and fallback variable screen info.
- Register helpers `pm2_RD()`, `pm2_WR()`, `pm2_RDAC_*()`, and `pm2v_RDAC_*()` abstract core and RAMDAC access.
- `pm2fb_ops` includes check/set mode, color register, blank, pan, accelerated fill/copy/image, sync, cursor, mmap, and default I/O-memory read/write helpers.
- Clock helpers `pm2_mnp()` and `pm2v_mnp()` search PLL divisors for requested pixel or memory clocks.

## Control Flow
- Init rejects disabled fb modesetting, parses built-in `video=pm2fb:` options when not a module, and registers a PCI driver for TVP4020/Permedia2/Permedia2V IDs.
- Probe removes conflicting aperture users, enables PCI, allocates `fb_info`, identifies chip type, maps registers, stashes memory config, optionally supplies manual memory timing for known uninitialized boards, derives framebuffer size from memory config, maps framebuffer write-combined, optionally enables write combining, allocates a pixmap buffer, parses/falls back to a video mode, allocates cmap, registers fbdev, and stores PCI driver data.
- Mode validation rejects unsupported bpp, interlace, x panning, virtual-x mismatch, too-large geometry, overlarge memory use, zero/too-fast pixclock, and normalizes color bitfields.
- `pm2fb_set_par()` resets and reconfigures the card, clears palette, programs memory/pixel clocks, horizontal/vertical timings, framebuffer modes, endian aperture behavior, RAMDAC color format, screen stride/base, and video enable/sync bits.
- Acceleration paths clip operations to virtual bounds and program Permedia2 render registers; unsupported states fall back to cfb helpers.
- Cursor support has distinct paths for Permedia2 and Permedia2V RAMDAC cursor registers.
- Remove unregisters fbdev, disables write combining, unmaps/release resources, deallocates cmap/pixmap, releases `fb_info`, and disables PCI.

## Dependencies
- PCI, aperture conflict removal, fbdev, module parameter, memory mapping, delay, and write-combine APIs.
- Hardware register definitions from `<video/permedia2.h>` and board timing constants from `<video/cvisionppc.h>`.
- Generic cfb software fallbacks and fbdev mode database.

## Integration Points
- PCI IDs cover `PCI_DEVICE_ID_TI_TVP4020`, `PCI_DEVICE_ID_3DLABS_PERMEDIA2`, and `PCI_DEVICE_ID_3DLABS_PERMEDIA2V`.
- The driver participates in console/fbdev acceleration through `FBINFO_HWACCEL_*` flags and uses `FBINFO_HWACCEL_DISABLED` when `noaccel` is requested.
- `fb_find_mode()` supplies initial modes from `mode_option`; userspace can later use fbdev mode setting and pan APIs.
- `arch_phys_wc_add()` optimizes framebuffer CPU writes unless `nomtrr` is set.

## Risks
- Global `pm2fb_fix` and module options make the source comment about weak multiple-board support material: multiple devices would share mutable fixed-info state.
- Hardware reset restores stashed memory config and may rely on firmware-initialized state except for a few known board cases.
- Acceleration and cursor code writes many hardware registers directly; bpp/endian edge cases are high-risk.
- `pm2fb_check_var()` modifies requested x resolution alignment and color bitfields, so callers must use returned `var`.
- PCI probe error labels mix `err` and `retval`; returned errors can be less precise than the failing operation.

## Test/Build Signals
- Build requires `CONFIG_PCI`, Permedia2 register headers, and fbdev cfb helpers.
- Probe logs should identify the chip and framebuffer memory size.
- Test matrix should cover 8/16/24/32 bpp, big- and little-endian builds where possible, acceleration enabled/disabled, hardware cursor enabled/disabled, blanking levels, y-panning, and mmap.
- Regression checks should include known uninitialized-board memory timing paths and mode rejection for too-large or too-fast modes.
