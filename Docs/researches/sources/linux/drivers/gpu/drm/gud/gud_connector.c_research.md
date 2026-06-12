# Research: sources/linux/drivers/gpu/drm/gud/gud_connector.c

## Purpose

This file implements connector handling for the Generic USB Display driver. It queries connector descriptors, creates DRM connectors and encoders, handles hotplug/status polling, reads EDID or gadget-provided modes, maps GUD connector properties to DRM TV/backlight state, and registers optional backlight devices.

## Important APIs/Data Structures

- `struct gud_connector` wraps `struct drm_connector`, `struct drm_encoder`, optional `struct backlight_device`, a work item, supported property IDs, initial TV state, and initial brightness.
- `gud_get_connectors()` is the file's external entry point and creates all gadget-reported connectors.
- `gud_connector_fill_properties()` serializes connector state into `struct gud_property_req` entries used by `gud_pipe.c` state checks.
- Connector helper funcs provide `.detect_ctx`, `.get_modes`, and `.atomic_check`; connector funcs handle fill modes, register/unregister, destroy, reset, and atomic state duplication/destruction.
- Backlight integration uses `gud_connector_backlight_update_status_work()` and `gud_connector_backlight_ops`.

## Control Flow

- `gud_get_connectors()` reads `GUD_REQ_GET_CONNECTORS`, validates descriptor array size, and calls `gud_connector_create()` for each descriptor.
- Connector creation maps the GUD connector type to a DRM connector type, initializes helper and connector funcs, applies polling/interlace/doublescan flags, adds properties, initializes a simple encoder, and attaches it.
- Detection optionally sends `GUD_REQ_SET_CONNECTOR_FORCE_DETECT`, reads `GUD_REQ_GET_CONNECTOR_STATUS`, converts protocol status to DRM connector status, and increments `epoch_counter` when the gadget reports a change.
- Mode probing first tries `GUD_REQ_GET_CONNECTOR_EDID`; valid EDID updates the connector and can provide modes. If needed, it then reads `GUD_REQ_GET_CONNECTOR_MODES`, converts `gud_display_mode_req` values to DRM modes, and falls back to EDID modes when no explicit modes were added.
- Property setup reads `GUD_REQ_GET_CONNECTOR_PROPERTIES`, creates corresponding DRM TV properties or records backlight brightness, stores supported property IDs, and seeds the initial connector state.
- Backlight updates run through a workqueue, allocate an atomic state, update `connector_state->tv.brightness`, and commit to avoid KMS locks under the backlight lock.

## Dependencies

This file depends on DRM connector, encoder, EDID, atomic, probe-helper, TV property, and backlight APIs. It uses GUD protocol constants from `<drm/gud.h>` and internal USB helpers plus display-mode conversion helpers from `gud_internal.h`.

## Integration Points

- `gud_drv.c` calls `gud_get_connectors()` during USB probe after CRTC/plane setup.
- `gud_pipe.c` calls `gud_connector_fill_properties()` while building `GUD_REQ_SET_STATE_CHECK`.
- Backlight class devices expose brightness changes to userspace and translate them back into connector atomic state.
- DRM polling and mode probing use the connector helper callbacks to surface USB gadget state to userspace.

## Risks

- The driver supports only one active connector in the pipe state path, but this file can create multiple connectors; state validation must reject unsupported combinations.
- EDID sizes and mode array sizes are protocol-controlled and must remain strictly validated to avoid malformed data.
- Backlight updates are asynchronous and atomic; failure paths log errors but userspace may only see delayed or failed brightness application.
- TV mode enum names are shared driver-wide, so multiple connectors using `tv.mode` must report compatible mode-name sets.
- Unknown future properties are ignored, which preserves forward compatibility but may hide gadget capabilities from userspace.

## Test/Build Signals

- Build signal: successful compile confirms current DRM TV/backlight APIs and GUD protocol structs match.
- Runtime signal: connector list appears with expected types, EDID or protocol modes are visible, hotplug changes update status, and backlight devices register for connectors that report brightness.
- Failure signal: "Invalid EDID size", "Invalid display mode array size", or "Failed to add properties" logs identify protocol or property mapping problems.
