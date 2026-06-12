# Research: sources/linux/drivers/gpu/drm/logicvc/logicvc_crtc.c

## Purpose
Implements the LogiCVC DRM CRTC, including mode validation, timing register programming, signal polarity setup, vblank enable/disable, pending page-flip event handling, and CRTC initialization.

## Important APIs/Data Structures
Important entry points are `logicvc_crtc_init()` and `logicvc_crtc_vblank_handler()`. Static DRM callbacks include atomic begin/enable/disable, `enable_vblank`, and `disable_vblank`. The private state is `struct logicvc_crtc` from the header, which wraps `drm_crtc` and one pending event pointer.

## Control Flow
Atomic enable derives front porch, sync length, back porch, and active dimensions from the adjusted mode, writes them to timing registers, programs signal bits from mode flags and connector bus flags, resets internal state through `LOGICVC_DTYPE_REG`, enables vblank, and captures pending events. Vblank IRQ handling calls DRM vblank accounting and sends a stored event.

## Dependencies
Depends on DRM atomic helpers, vblank helpers, OF graph, GEM DMA headers, `logicvc_drm`, `logicvc_layer`, `logicvc_interface`, and `logicvc_regs`.

## Integration Points
Called during platform probe after layers are initialized so the primary plane can be attached. IRQ handling in `logicvc_drm.c` dispatches V_SYNC status to `logicvc_crtc_vblank_handler()`.

## Risks
Event ownership across atomic begin/enable/disable and vblank IRQ is sensitive to locking. Timing registers subtract one from derived values, so invalid zero porch/sync values would underflow. Interlaced modes are rejected, but other hardware limits are mostly enforced elsewhere.

## Test/Build Signals
Build signal is registration of a DRM CRTC with helper callbacks. Runtime signals include working modeset, vblank event delivery, and correct display polarity with connected panels or bridges.
