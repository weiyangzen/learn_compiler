# Research: sources/linux/drivers/gpu/drm/xen/xen_drm_front.h

## Purpose
Defines the shared data model and cross-file API for the Xen DRM frontend. It documents supported buffer allocation modes and driver limitations.

## Important APIs/Data Structures
`struct xen_drm_front_info` owns Xenbus state, event pairs, configuration, IO lock, and display-buffer list. `struct xen_drm_front_drm_pipeline` combines a simple display pipe, virtual connector, pending vblank event, timeout work, and connector mode dimensions. `struct xen_drm_front_drm_info` owns the DRM device and pipelines.

## Control Flow
The header has no executable flow, but it defines the handoff between modules: KMS calls mode set/page flip APIs, GEM calls dbuf create/free APIs, and event-channel code calls frame-done delivery.

## Dependencies
It depends on Linux scatterlist declarations, DRM connector/simple-KMS declarations, and `xen_drm_front_cfg.h`.

## Integration Points
This header is included by all Xen DRM frontend source files. Pointer-derived cookies from framebuffers and GEM objects are the protocol identifiers used by the backend request layer.

## Risks
The documented limitations are functional constraints: one primary plane, one XenStore-provided mode per connector, and fixed 60 Hz CRTC behavior. The pointer-cookie scheme requires matching attach/detach lifetime discipline.

## Test/Build Signals
Compilation validates that DRM and configuration types are visible. Runtime validation depends on successful creation of `xen_drm_front_info`, event channel pairs, and KMS pipelines.
