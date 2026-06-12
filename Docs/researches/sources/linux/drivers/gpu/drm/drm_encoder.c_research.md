# Research: sources/linux/drivers/gpu/drm/drm_encoder.c

## Purpose
`drm_encoder.c` implements DRM core encoder object registration, lifetime management, managed-resource allocation helpers, debugfs registration callbacks, and the userspace `GETENCODER` ioctl response.

## Important APIs/Data Structures
- `drm_encoder_enum_list[]` maps UAPI encoder type values to names used for default encoder names and enum strings.
- `__drm_encoder_init()` is the shared initializer. It creates the mode object, assigns device/type/callbacks/name, initializes the bridge chain, appends to `dev->mode_config.encoder_list`, and assigns the 0..31 encoder index used by bitmasks.
- `drm_encoder_init()` initializes driver-owned encoders and requires a `destroy` callback warning because the driver must clean up and free the object.
- `drm_encoder_cleanup()` detaches bridges, unregisters the mode object, frees the name, removes the list entry, decrements the encoder count, and clears the structure.
- `__drmm_encoder_alloc()` and `drmm_encoder_init()` integrate encoder cleanup with DRM managed resources; managed encoders must not provide a `destroy` hook.
- `drm_encoder_register_all()` and `drm_encoder_unregister_all()` call debugfs add/remove and optional late/early register hooks for every encoder on a device.
- `drm_mode_getencoder()` fills `struct drm_mode_get_encoder` for userspace, including current CRTC, encoder type/id, possible CRTCs, and possible clones.

## Control Flow
Initialization first enforces the 32-encoder bitmask limit, registers a DRM mode object, allocates or formats the encoder name, initializes the bridge-chain list, and then publishes the encoder on the device encoder list. Cleanup walks the bridge chain safely and detaches each bridge before unregistering and removing the encoder.

Managed initialization wraps the same core initializer but registers `drmm_encoder_alloc_release()` through `drmm_add_action_or_reset()`. If action registration fails, the managed cleanup action resets the partially initialized encoder. Managed allocation embeds the encoder at a supplied container offset after `drmm_kzalloc()`.

The ioctl path validates `DRIVER_MODESET`, resolves the encoder id, locks `connection_mutex`, derives the active CRTC through `drm_encoder_get_crtc()`, applies lease filtering, unlocks, and returns the public encoder fields. For atomic drivers, `drm_encoder_get_crtc()` derives the CRTC from connector state and avoids returning stale legacy `encoder->crtc` data.

## Dependencies
The file depends on Linux export support and DRM bridge, device, driver, encoder, managed-resource, print, CRTC-internal, and internal debugfs/lease helpers. It also depends on mode object registration and connector-list iteration from the wider DRM mode-config core.

## Integration Points
Display drivers call `drm_encoder_init()`, `drmm_encoder_init()`, or `drmm_encoder_alloc()` while building their mode-config objects. Bridge drivers are integrated through each encoder's `bridge_chain`, which is detached during cleanup. DRM device registration/unregistration calls the all-encoder hooks to create debugfs nodes and run optional encoder callbacks. Userspace observes encoder metadata through `drm_mode_getencoder()`.

## Risks
Encoder indexes are limited to 32 because many fields are bitmasks; exceeding the limit fails initialization. The default name lookup assumes `encoder_type` is a valid index into `drm_encoder_enum_list`. Mixing managed encoders with a non-NULL `destroy` callback is rejected to avoid double cleanup. Runtime encoder removal is awkward because encoder indexes are treated as static; cleanup decrements the count but does not renumber later encoders. The ioctl path must preserve lease filtering and avoid stale CRTC data for atomic drivers.

## Test/Build Signals
Build signals are successful DRM core compilation with bridge and managed-resource support. Functional signals include driver encoder init/cleanup without leaks, managed encoder cleanup at DRM device release, bridge detachment during cleanup, debugfs encoder node creation/removal, `late_register`/`early_unregister` error handling, correct `GETENCODER` results for atomic and legacy drivers, and lease-filtered CRTC/possible-CRTC fields.
