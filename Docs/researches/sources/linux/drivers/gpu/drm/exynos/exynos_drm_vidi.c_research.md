# Research: sources/linux/drivers/gpu/drm/exynos/exynos_drm_vidi.c

## Purpose
`exynos_drm_vidi.c` implements the Exynos virtual display interface. It provides a virtual CRTC, encoder, connector, planes, fake or user-provided EDID, synthetic vblank timing, and connection control through sysfs and an Exynos DRM ioctl.

## Important APIs and Data Structures
- `struct vidi_context` owns the DRM encoder, connector, CRTC, three Exynos planes, EDID pointer, connection state, timer, and lock.
- `vidi_connection_ioctl()` lets userspace connect/disconnect the virtual display and optionally supply EDID.
- `vidi_crtc_ops` implements Exynos CRTC callbacks for vblank, plane updates, enable/disable, and atomic flush.
- `fake_edid_info` is the fallback EDID used when no raw EDID is supplied.
- `vidi_win_types` creates primary, overlay, and cursor planes.

## Control Flow
Probe allocates context, initializes the fake-vblank timer and mutex, stores driver data, and registers the component. Bind stores the DRM device, optionally exposes the device through Exynos private state, initializes three planes with `exynos_plane_init()`, creates an Exynos VIDI CRTC, initializes a simple TMDS encoder, sets possible CRTCs, and creates a virtual connector. Connection changes through sysfs or ioctl update `ctx->connected`, manage `ctx->raw_edid`, and trigger `drm_helper_hpd_irq_event()`. Vblank enable arms a 50 Hz timer; the timer calls `drm_crtc_handle_vblank()` and re-arms while vblank remains enabled.

## Dependencies
The driver depends on Linux component and platform-device support, timers, DRM atomic/EDID/probe/vblank/simple-KMS helpers, Exynos CRTC and plane helpers, Exynos framebuffer DMA helpers, and the Exynos private ioctl type `drm_exynos_vidi_connection`.

## Integration Points
VIDI joins the Exynos DRM component graph as `vidi_driver`. The Exynos DRM private structure stores `vidi_dev` so the ioctl can find the virtual display context. Plane setup reuses the common Exynos plane code, and CRTC callbacks use the same Exynos display abstraction as hardware display engines.

## Risks
The connector destroy callback is empty because the component framework owns cleanup; mismatched DRM core expectations could leak connector resources. `vidi_connection_ioctl()` reads the EDID extension count from userspace before allocating the full buffer, so validation depends on later EDID parsing and allocation bounds. Plane update only logs the DMA address, so VIDI is a test/virtual output rather than a real scanout engine.

## Test and Build Signals
Build coverage requires `CONFIG_DRM_EXYNOS_VIDI`. Runtime signals include sysfs `connection` toggles, ioctl connect/disconnect with valid and invalid EDID, HPD event generation, connector mode enumeration from fake EDID, and stable synthetic vblank/page-flip events at the fixed 50 Hz cadence.
