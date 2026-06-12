# Research: sources/linux/drivers/gpu/drm/display/drm_hdmi_cec_helper.c

## Purpose

This file provides a DRM connector helper for HDMI CEC adapters. It allocates and registers a CEC adapter tied to a DRM connector, maps CEC framework operations to driver callbacks, updates CEC physical address from connector events, and exposes helpers for drivers to report received and completed CEC messages.

## Important APIs/Data Structures

- `drmm_connector_hdmi_cec_register()` registers a managed CEC adapter for a connector.
- `drm_connector_hdmi_cec_received_msg()`, `drm_connector_hdmi_cec_transmit_attempt_done()`, and `drm_connector_hdmi_cec_transmit_done()` forward hardware events into the CEC core.
- `struct drm_connector_hdmi_cec_data` stores the `struct cec_adapter *` and driver callback table.
- `struct drm_connector_hdmi_cec_funcs` supplies driver operations for init, enable, logical address setup, transmit, and optional uninit.
- `drm_connector_hdmi_cec_adapter_funcs` updates CEC physical address through the connector's generic CEC hook table.

## Control Flow

- Registration validates the required callback table, allocates helper-private data, allocates a CEC adapter with connector info capability, and fills connector information from DRM metadata.
- Under `connector->cec.mutex`, it installs helper data and connector CEC functions, then calls the driver's `init()` callback.
- It registers the CEC adapter with the CEC framework and installs a DRM-managed cleanup action via `drmm_add_action_or_reset()`.
- CEC framework callbacks recover the DRM connector with `cec_get_drvdata()` and dispatch enable, logical-address, and transmit requests to the driver callback table.
- Physical address invalidation and setting are driven through the connector CEC function table and call `cec_phys_addr_invalidate()` or `cec_s_phys_addr()`.
- Managed cleanup unregisters the adapter, calls optional driver `uninit()`, frees helper data, and clears `connector->cec.data`.

## Dependencies

- CEC core APIs come from `<media/cec.h>`.
- Connector and managed lifetime integration uses `<drm/drm_connector.h>`, `<drm/drm_bridge.h>`, and `<drm/drm_managed.h>`.
- Locking is coordinated through `connector->cec.mutex`.
- Memory allocation uses kernel allocation helpers, and adapter lifetime follows CEC framework registration semantics.

## Integration Points

- HDMI bridge or connector drivers use this helper when the HDMI controller exposes a native CEC engine.
- Hotplug/EDID paths call generic connector CEC helpers, which reach the phys-address functions installed by this file.
- Hardware interrupt handlers or polling paths call the exported receive/transmit completion helpers to notify the CEC framework.
- The CEC userspace device node and logical address behavior are owned by the CEC framework after adapter registration.

## Risks

- Callback validation does not check that `funcs` itself is non-null before dereferencing; callers must pass a valid callback table.
- Error unwinding must keep `connector->cec.data` and adapter lifetime consistent. The file clears connector data on adapter delete paths, but changes here need careful lock handling.
- The CEC adapter can outlive DRM teardown from userspace's perspective; the comment relies on CEC framework registration checks to prevent freed-memory access after unregister.
- Driver callbacks are invoked from CEC framework contexts, so callback implementations must respect CEC locking, sleeping, and hardware access constraints.
- Physical address updates depend on HDMI connector hotplug/EDID code calling the generic connector CEC functions at the right time.

## Test/Build Signals

- Build signal: requires CEC media APIs and DRM managed-resource support.
- Registration signal: missing required callbacks should return `-EINVAL`; successful registration should create a CEC adapter with connector info populated from DRM.
- Runtime signal: hotplug address changes should propagate to `cec_s_phys_addr()` and disconnects should invalidate the physical address.
- Hardware signal: received CEC messages and transmit completion paths should surface through the CEC framework to userspace tools such as cec-ctl.
