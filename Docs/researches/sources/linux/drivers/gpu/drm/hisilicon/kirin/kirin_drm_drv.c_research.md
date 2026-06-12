# Research: sources/linux/drivers/gpu/drm/hisilicon/kirin/kirin_drm_drv.c

## Purpose
- Implements the Kirin DRM master platform driver and component orchestrator.
- Allocates the DRM device, initializes mode config, CRTC/planes through backend data, binds output components, registers DRM, and tears everything down.

## Important APIs/Data Structures
- `struct kirin_drm_private` owns one `kirin_crtc`, up to `KIRIN_MAX_PLANE` planes, and the backend hardware context.
- `kirin_drm_private_init()` allocates backend context through `driver_data->alloc_hw_ctx`, initializes planes, initializes the CRTC, and stores private state.
- `kirin_drm_kms_init()` initializes mode config, private display objects, component subdrivers, vblank, mode state, and polling.
- Component master ops `kirin_drm_bind()` / `kirin_drm_unbind()` manage DRM device registration and cleanup.
- Platform probe builds a component match from the remote OF graph endpoint.

## Control Flow
- Probe locates the remote output node and registers a component master with a match entry for the downstream component.
- Bind fetches backend data from OF match, allocates a DRM device, initializes KMS/backend objects, binds all components, initializes vblank, registers DRM, and starts DRM clients.
- Private initialization creates the ADE hardware context, initializes primary/overlay planes according to backend metadata, then initializes a CRTC with the primary plane and OF port.
- Cleanup reverses polling, atomic state, backend context, component binding, mode config, and DRM device references.

## Dependencies
- Depends on component framework, OF graph, DRM device/KMS/atomic/GEM DMA helpers, vblank, probe helper polling, and backend data from `kirin_drm_ade.c`.
- Uses `drm_of_component_match_add()` and `drm_of_find_possible_crtcs()`-compatible CRTC port setup.

## Integration Points
- Matches `"hisilicon,hi6220-ade"` and binds with the DSI component discovered from the device tree graph.
- Consumes `ade_driver_data` as a backend interface for all CRTC/plane/mode-config operations.
- The DSI driver binds as a component and attaches a bridge to the encoder.

## Risks
- `dev->mode_config.max_height` is assigned `driver_data->config_max_width`, which may be an implementation bug if width and height differ.
- CRTC port handling calls `of_node_put(port)` before assigning `crtc->port = port`, making OF node lifetime assumptions sensitive.
- Only up to `KIRIN_MAX_PLANE` planes are embedded; backend `num_planes` must not exceed that limit.
- Component binding depends heavily on a correct OF graph and attach timing from the DSI host.

## Test/Build Signals
- Build verifies backend data and DRM/component APIs.
- Runtime validation includes platform probe, component bind/unbind, vblank init, mode-config reset, DRM registration, and clean shutdown.
