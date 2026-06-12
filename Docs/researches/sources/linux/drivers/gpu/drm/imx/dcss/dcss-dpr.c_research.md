# Research: sources/linux/drivers/gpu/drm/imx/dcss/dcss-dpr.c

## Purpose
This file implements the DCSS Display Prefetch/Read (DPR) channels, programming framebuffer addresses, resolution, pixel format, tiling, rotation, RTRAM buffering, and run/stop state through the context loader.

## Important APIs/Data Structures
- `struct dcss_dpr`: owns three channels and references the context loader.
- `struct dcss_dpr_ch`: per-channel MMIO base, cached format/tile/pixel-size state, frame/mode/sys/rtram control values, and change flags.
- Public APIs initialize/exit, set resolution, addresses, enable state, format, rotation, and write changed system-control values.
- Format maps cover RGB component selection and YUV UV/luma swaps.

## Control Flow
Init allocates DPR state, maps all three channel regions, stores context-loader channel `CTX_SB_HP`, and masks DPR interrupts. Format programming caches pixel size, YUV/2-plane state, component ordering, RTRAM settings, and tile type. Resolution programming adjusts dimensions to tile/RTRAM alignment and writes one- or two-plane controls. Address programming enqueues luma/chroma base addresses and updates pitch bits. Enable caches system control and marks it changed; `dcss_dpr_write_sysctrl()` later emits changed sysctrl writes while the context-loader lock is held. Exit stops all channels directly.

## Dependencies
- Linux device, allocation, and DRM format/modifier definitions.
- `dcss-dev.h` for context-loader and register helpers.
- DRM rotation flags and format metadata.

## Integration Points
- Plane code outside this work item calls DPR APIs during atomic updates.
- Context loader commits DPR writes with other display updates.
- `dcss_ctxld_enable_locked()` calls `dcss_dpr_write_sysctrl()` before starting a context load.

## Risks
- Unsupported modifiers on channel 0 trigger `WARN_ON(1)` but do not return errors here.
- Dimension adjustment depends on pixel size and tile mode; incorrect format metadata can under-program buffers.
- System-control writes are delayed until context-loader commit, so callers must ensure commits are armed.
- Exit writes directly rather than through context loader.

## Test/Build Signals
- Init fails on allocation or ioremap failure.
- Runtime plane updates validate format/modifier behavior and DPR FIFO/read error IRQ status indirectly.
