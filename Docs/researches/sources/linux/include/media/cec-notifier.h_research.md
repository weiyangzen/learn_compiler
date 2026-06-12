# Research: sources/linux/include/media/cec-notifier.h

## Purpose
This header defines the CEC notifier interface used to propagate HDMI connector physical-address and EDID changes from HDMI/display drivers to CEC adapter drivers.

## Important APIs/Data Structures
- Opaque `struct cec_notifier` instances are keyed by HDMI device and optional connector name.
- `cec_notifier_conn_register()` and `cec_notifier_conn_unregister()` are used by connector-owning drivers.
- `cec_notifier_cec_adap_register()` and `cec_notifier_cec_adap_unregister()` bind a CEC adapter to the notifier.
- `cec_notifier_set_phys_addr()`, `cec_notifier_set_phys_addr_from_edid()`, and `cec_notifier_phys_addr_invalidate()` update the address visible to the CEC side.
- `cec_notifier_parse_hdmi_phandle()` resolves a device-tree HDMI phandle for drivers that need a notifier key.

## Control Flow
An HDMI connector driver registers or finds a notifier, then updates physical address directly or via EDID parsing as connector state changes. A CEC adapter driver registers its adapter against the same key. The CEC notifier core connects both sides and forwards updates until both sides unregister and the refcount reaches zero.

## Dependencies
The header includes `<linux/err.h>` and `<media/cec.h>`, and forward-declares `struct device`, `struct edid`, `struct cec_adapter`, and `struct cec_notifier`. The real APIs are available only when `CONFIG_CEC_CORE` is reachable and `CONFIG_CEC_NOTIFIER` is enabled.

## Integration Points
It integrates DRM/HDMI bridge or connector drivers with the CEC core without requiring a direct device-driver dependency. The fallback inline stubs let callers compile when notifier support is disabled, returning sentinel non-NULL notifier pointers for register calls and `ERR_PTR(-ENODEV)` for phandle parsing.

## Risks
Using the fallback sentinel as a real object would be invalid; callers must only pass it back to notifier helpers. Refcount balance between connector and adapter registration paths is essential. EDID-driven address updates depend on correct EDID lifetime and parsing. Mis-keyed `hdmi_dev` or `port_name` values prevent the HDMI and CEC sides from meeting.

## Test/Build Signals
Builds should cover both enabled and disabled notifier configurations. Functional tests should register connector and adapter in either order, update EDID physical addresses, invalidate addresses on disconnect, unregister NULL safely, and verify phandle failure behavior when device-tree data is absent.
