# Research: sources/linux/drivers/gpu/drm/arm/display/komeda/komeda_kms.h

## Purpose
This header defines Komeda's DRM-facing KMS objects: plane, plane state, writeback connector, CRTC, CRTC state, and KMS device wrapper. It also declares setup, event, and lifecycle APIs.

## Important APIs/data structures
`struct komeda_plane` wraps `drm_plane` and points to a layer capability group. `struct komeda_plane_state` adds z-list linkage and layer-split flag. `struct komeda_wb_connector` wraps DRM writeback. `struct komeda_crtc` binds master/slave pipelines, writeback, disable completion, and encoder. `struct komeda_crtc_state` tracks active/affected pipelines, clock ratio, and slave z-order. `struct komeda_kms_dev` embeds `drm_device`.

## Control flow
Inline helpers determine writeback-only state, connector-only changes, and horizontal flip semantics after DRM rotation simplification. Declarations expose KMS attach/detach/shutdown, object creation, CRTC event handling, and flush-wait behavior.

## Dependencies
It depends on DRM atomic, blend, device, writeback, and print headers plus Komeda pipeline types included indirectly.

## Integration points
All generic KMS source files use these wrappers to move between DRM core objects and Komeda-specific state. D71 component programming receives state created through these KMS wrappers.

## Risks
Container conversions must match embedded struct layout. `has_flip_h()` encodes rotation/reflect semantics used by split data-flow math; incorrect behavior causes left/right split errors.

## Test/build signals
Compile validates container conversions and declarations. Runtime signals include correct plane/CRTC ownership, writeback-only commit handling, and split-plane behavior under rotations/reflections.
