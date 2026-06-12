# Research: sources/linux/drivers/gpu/drm/display/drm_hdmi_cec_notifier_helper.c

## Purpose

This file provides the alternative HDMI CEC integration path for DRM connectors that use a CEC notifier rather than a connector-owned CEC adapter. It registers a `cec_notifier` for a connector, installs DRM connector CEC physical-address hooks, and unregisters the notifier through DRM managed cleanup.

## Important APIs/Data Structures

- `drmm_connector_hdmi_cec_notifier_register()` creates a connector notifier with `cec_notifier_conn_register()`.
- `drm_connector_cec_notifier_funcs` supplies `phys_addr_invalidate` and `phys_addr_set` callbacks for generic DRM connector CEC handling.
- `connector->cec.data` stores the notifier pointer, and `connector->cec.funcs` points to the notifier callback table.
- `struct cec_connector_info` carries DRM connector identity into the CEC notifier subsystem.

## Control Flow

- Registration fills `cec_connector_info` from the DRM connector and registers a notifier for the provided port name and device.
- Under `connector->cec.mutex`, it stores the notifier pointer and function table in the connector CEC state.
- It registers `drm_connector_hdmi_cec_notifier_unregister()` as a DRM-managed cleanup action.
- Physical-address invalidation and setting callbacks cast `connector->cec.data` back to the notifier and call the corresponding CEC notifier APIs.
- Cleanup unregisters the notifier and clears `connector->cec.data`.

## Dependencies

- CEC notifier APIs come from `<media/cec-notifier.h>`, with base CEC definitions from `<media/cec.h>`.
- DRM connector metadata and managed cleanup come from DRM connector and managed-resource headers.
- Synchronization relies on `connector->cec.mutex` during registration.

## Integration Points

- Drivers use this helper when a separate CEC device or bridge consumes physical address notifications for the HDMI connector.
- HDMI hotplug/EDID handling calls generic connector CEC functions, which reach the notifier callbacks installed here.
- The port name and device passed to registration must match the CEC consumer's notifier lookup expectations.
- DRM managed cleanup ties notifier unregistration to the DRM device lifecycle.

## Risks

- The helper does not reject an existing `connector->cec.data`, so callers should not register both notifier and adapter helpers on the same connector.
- Physical address callbacks assume `connector->cec.data` remains a valid notifier pointer; teardown ordering must prevent concurrent use after cleanup.
- Registration returns `-ENOMEM` when notifier creation fails, but later users may see missing CEC address updates rather than display failures if callers ignore the error.
- The notifier path only propagates physical address changes; it does not provide transmit/receive CEC adapter operations.

## Test/Build Signals

- Build signal: requires CEC notifier support and DRM managed-resource APIs.
- Registration signal: a successful call should populate `connector->cec.data` and install the notifier CEC function table.
- Runtime signal: connect/EDID updates should call `cec_notifier_set_phys_addr()`, and disconnects should call `cec_notifier_phys_addr_invalidate()`.
- Teardown signal: DRM device release should unregister the notifier once and clear connector notifier data.
