# Research: sources/linux/drivers/gpu/drm/rockchip/rockchip_drm_vop.c

## Purpose
`rockchip_drm_vop.c` implements the legacy Rockchip VOP display controller as a DRM component. It creates a CRTC and planes, programs window registers for scanout, handles atomic enable/disable/flush paths, manages clocks/runtime PM/IOMMU attachment, supports AFBC on capable hardware, updates gamma LUTs, and services VOP interrupts.

## Important APIs/Data Structures
- `struct vop` is the device instance: CRTC, DRM device, register mappings, register backup array, locks, clocks, reset controls, IRQ state, optional RGB encoder, and flexible array of `vop_win`.
- `struct vop_win` binds a DRM plane to per-window hardware data and optional YUV-to-RGB coefficient data.
- Register access is abstracted through `vop_reg_set()`, `VOP_REG_SET`, `VOP_WIN_SET`, and related macros from the VOP header/data tables.
- Plane callbacks are collected in `vop_plane_funcs` and `plane_helper_funcs`.
- CRTC callbacks are collected in `vop_crtc_funcs` and `vop_crtc_helper_funcs`.
- `rockchip_drm_wait_vact_end()` is exported for waiting on a line-flag IRQ at active-video end.
- `vop_component_ops` exposes bind/unbind to the Rockchip DRM component framework.

## Control Flow
Binding allocates `struct vop`, maps MMIO and optional LUT memory, initializes windows, creates DRM planes/CRTC, enables runtime PM, resets and snapshots registers in `vop_initial()`, requests a shared IRQ, optionally initializes internal RGB output, and initializes DMA mapping.

Atomic plane checking validates scaling limits, format conversion, YUV alignment, rotation restrictions, and AFBC constraints. Atomic plane update computes source/destination sizes, hardware start positions, GEM DMA addresses, AFBC header programming, YUV plane addresses, scaling factors, swaps, alpha blending, and enable bits.

Atomic CRTC enable resumes PM, enables clocks, attaches DMA/IOMMU mapping, restores backed-up registers, disables stale windows when needed, programs output pins, dither/out mode, timing registers, line flag, pixel clock, standby state, and gamma. Atomic flush toggles AFBC enable, writes config-done, arms vblank events, and defers old framebuffer unrefs until vblank. Disable waits for DSP hold-valid before disabling clocks and detaching DMA.

## Dependencies
- Depends on DRM atomic, plane, CRTC, vblank, flip-work, framebuffer, color-management, and self-refresh helpers.
- Uses Linux runtime PM, clocks, reset controls, MMIO, completions, spinlocks, mutexes, IRQs, and OF graph ports.
- Consumes Rockchip GEM addresses and shared DMA helpers declared in `rockchip_drm_drv.h`.
- Optionally integrates RGB output through `rockchip_rgb_init()` and `rockchip_rgb_fini()`.

## Integration Points
- `vop_component_ops` is registered by the Rockchip DRM platform-driver stack.
- Encoders write `rockchip_crtc_state`; VOP reads it to select LVDS/eDP/HDMI/DSI/DP output enables and bus mode.
- Framebuffers created through Rockchip GEM supply `rockchip_gem_object.dma_addr` for scanout.
- The exported active-end wait function can be used by other Rockchip display components that need scanout synchronization.

## Risks
- Register backup and write-mask behavior must stay synchronized with hardware register definitions; incorrect masks can corrupt unrelated fields.
- IRQ enable/clear is protected by `irq_lock`; changes around vblank or line-flag handling risk races with shared IOMMU IRQs.
- AFBC support allows only one AFBC plane and disallows offsets/rotation; relaxing this requires careful hardware validation.
- Framebuffer lifetime is deferred through flip work; async cursor updates can queue many old framebuffers before vblank.
- Enable/disable ordering is sensitive: clocks, runtime PM, IOMMU attach, standby, vblank, and DSP hold-valid waits prevent scanout from touching invalid memory.

## Test/Build Signals
- Build coverage requires SoC VOP data tables to match the register abstractions in `rockchip_drm_vop.h`.
- Runtime tests should cover modeset enable/disable, self-refresh exit, vblank events, async cursor updates, YUV and RGB planes, scaling, mirroring, AFBC rejection/acceptance, gamma LUT updates, and suspend/resume.
- Hardware error signals include unknown IRQ logs, vblank IRQ stuck timeout, DSP hold timeout during disable, and bus-error interrupt reports.
