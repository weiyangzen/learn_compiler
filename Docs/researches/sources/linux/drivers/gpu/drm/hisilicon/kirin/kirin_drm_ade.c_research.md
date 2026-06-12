# Research: sources/linux/drivers/gpu/drm/hisilicon/kirin/kirin_drm_ade.c

## Purpose
- Implements the Kirin ADE display controller backend for the Kirin DRM master.
- Owns ADE hardware context allocation, clocks/resets, CRTC helpers, plane helpers, RDMA/clip/compositor programming, vblank IRQ handling, QoS setup, and DRM driver data.

## Important APIs/Data Structures
- `struct ade_hw_ctx` stores MMIO base, reset controller, IRQ, clocks, display core clock rate, power state, and owning CRTC.
- `ade_formats[]` maps DRM fourcc formats to ADE hardware format encodings; `channel_formats[]` exposes supported plane formats.
- Core hardware helpers include `ade_init()`, `ade_power_up()`, `ade_power_down()`, `ade_set_pix_clk()`, `ade_ldi_set_mode()`, `ade_display_enable()`, and `ade_set_medianoc_qos()`.
- Plane programming flows through `ade_rdma_set()`, `ade_clip_set()`, `ade_compositor_routing_set()`, `ade_update_channel()`, and disable counterparts.
- `ade_driver_data` exports the CRTC/plane/mode-config callbacks and hardware-context hooks consumed by `kirin_drm_drv.c`.

## Control Flow
- Hardware context allocation maps MMIO, gets resets/clocks/IRQ, requests the frame-end IRQ, sets core clock rate, initializes hardware, and returns a context to the master driver.
- CRTC atomic enable powers clocks/resets, initializes QoS/display path, enables vblank, and marks the CRTC enabled; disable turns off display and clocks.
- Mode setting adjusts the pixel clock and programs LDI horizontal/vertical timing, polarity, size, work mode, and output format.
- Atomic begin powers up hardware before updates; atomic flush toggles reload bits, waits for reload completion, emits events, and may dump registers under debug.
- Plane update validates bounds/no scaling, then programs RDMA source, clipping, color transform bypass, compositor routing, alpha blending, and reload bits for the selected channel.

## Dependencies
- Depends on DRM atomic/GEM DMA helpers, platform resources, clocks, resets, IRQs, and the ADE register header.
- Integrated through `struct kirin_drm_data` rather than direct calls from the master.

## Integration Points
- Provides the sole `ade_driver_data` matched by `kirin_drm_drv.c` for `"hisilicon,hi6220-ade"`.
- Feeds the DSI encoder through the OF/component graph and CRTC port setup.
- Exposes the CRTC/plane operations used by generic DRM atomic commits and vblank handling.

## Risks
- Plane update programming spans RDMA, clip, transform, and compositor blocks; missing a reload bit can leave stale state active.
- Power sequencing has multiple clocks and reset operations; partial failures can leave ADE disabled or leaking clock state.
- Mode-config max height appears driven by the master, so ADE data must be synchronized with `kirin_drm_drv.c` mode limits.
- Debug register dumping is extensive and can be noisy if enabled.

## Test/Build Signals
- Build verifies all DRM callback signatures, clock/reset APIs, and register constants.
- Runtime signals include successful IRQ request, vblank events, mode setting over DSI, plane updates with supported formats, reload completion, and clean power-down.
