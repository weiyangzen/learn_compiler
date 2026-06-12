# Research: sources/linux/drivers/gpu/drm/i915/display/intel_connector.c

## Purpose
`intel_connector.c` implements connector-type-independent i915 DRM connector helpers: allocation/reset, destruction, registration, encoder attachment, modeset retry work, hardware-state queries, EDID mode import, DDC mode probing, and shared connector properties.

## Important APIs/Data Structures
- Allocation/lifetime: `intel_connector_alloc()`, `intel_connector_free()`, `intel_connector_destroy()`, `intel_connector_register()`, and `intel_connector_unregister()`.
- Retry work: `intel_connector_queue_modeset_retry_work()` and `intel_connector_cancel_modeset_retry_work()`.
- Attachment/state: `intel_connector_attach_encoder()`, `intel_connector_get_hw_state()`, and `intel_connector_get_pipe()`.
- Mode helpers: `intel_connector_update_modes()` and `intel_ddc_get_modes()`.
- Property helpers: `intel_attach_force_audio_property()`, `intel_attach_broadcast_rgb_property()`, `intel_attach_aspect_ratio_property()`, `intel_attach_hdmi_colorspace_property()`, `intel_attach_dp_colorspace_property()`, and `intel_attach_scaling_mode_property()`.
- `intel_connector_init()` allocates an initial `intel_digital_connector_state`, resets the DRM connector, initializes panel allocation, and sets up retry work.

## Control Flow
- `intel_connector_alloc()` allocates `struct intel_connector`, initializes default state and panel storage, and returns NULL on failure.
- Connector-specific init code calls DRM connector init, then uses `intel_connector_attach_encoder()` to bind to an encoder.
- On link failure, queueing retry work takes a connector reference, schedules work on `display->wq.unordered`, marks link status bad under mode config mutex, emits a hotplug event, and releases the reference.
- Register/unregister delegate panel work and debugfs setup.
- EDID helpers update connector display info and add modes, with DDC reads handled via DRM EDID helpers.
- Property helpers lazily create shared display properties and attach them to connector objects.

## Dependencies
- Uses Linux workqueues, I2C, slab allocation, DRM atomic helpers, EDID helpers, probe helpers, and DRM property APIs.
- Depends on i915 structures and helpers from `intel_display_core.h`, `intel_display_types.h`, `intel_panel.h`, `intel_hdcp.h`, and debugfs support.

## Integration Points
- Called by specific connector implementations such as CRT, HDMI, DP, eDP, LVDS, and panel code.
- Shared properties are stored in `display->properties` for reuse across connectors.
- Modeset retry work interacts with userspace through link-status property updates and hotplug uevents.
- Connector destroy coordinates with HDCP, panel, DRM cleanup, EDID storage, and MST port references.

## Risks
- Lifetime is reference-sensitive around retry work; missing cancellation or get/put imbalance can leak or use freed connectors.
- `intel_connector_free()` is only safe before successful `drm_connector_init()`; later cleanup must use destroy callbacks.
- Shared property creation can fail silently, so callers must tolerate absent optional properties.
- `intel_connector_get_pipe()` requires the connection mutex and asserts it.

## Test/Build Signals
- Build coverage checks DRM helper signature compatibility.
- Runtime signals include hotplug uevents, link-status BAD transitions, debugfs connector entries, EDID mode lists, and panel registration failures.
- Tests should cover queued/cancelled retry work, connector teardown with pending work, EDID read success/failure, and property presence on connector types.
