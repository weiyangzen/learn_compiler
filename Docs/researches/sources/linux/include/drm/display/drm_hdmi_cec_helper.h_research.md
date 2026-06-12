# Research: sources/linux/include/drm/display/drm_hdmi_cec_helper.h

## Purpose
This header declares helpers for registering HDMI CEC support tied to a DRM connector, forwarding received/transmitted messages, and optionally registering a CEC notifier.

## Important APIs/data structures
- `struct drm_connector_hdmi_cec_funcs` provides hardware-specific `init`, `uninit`, `enable`, `log_addr`, and `transmit` callbacks.
- `drmm_connector_hdmi_cec_register()` registers a managed CEC adapter for a connector.
- `drm_connector_hdmi_cec_received_msg()` forwards received CEC messages to the adapter.
- `drm_connector_hdmi_cec_transmit_done()` and `drm_connector_hdmi_cec_transmit_attempt_done()` report transmission results.
- `drmm_connector_hdmi_cec_notifier_register()` registers a notifier when `CONFIG_DRM_DISPLAY_HDMI_CEC_NOTIFIER_HELPER` is enabled; otherwise it is an inline success stub.

## Control flow
Drivers register connector CEC support with callbacks and device/name metadata. The CEC core invokes callback operations for enablement, logical address assignment, and transmit. Hardware IRQ/poll paths feed received messages and transmit completion status back through the helper APIs. Optional notifier registration advertises CEC physical-address association.

## Dependencies
The header includes Linux types and forward declares DRM connector, CEC message, and device types. The notifier helper is Kconfig-gated.

## Integration points
It links DRM HDMI connectors to the Linux CEC framework and, optionally, CEC notifier infrastructure. HDMI bridge drivers implement the callback table using hardware-specific CEC registers or mailbox logic.

## Risks
CEC transmit completion status must be reported exactly once per attempt/message. Logical address callbacks may be invoked multiple times. Disabled notifier support silently returns success, so callers cannot infer that notifier functionality exists from the return value alone. Incorrect physical-address/notifier wiring can break CEC routing.

## Test/build signals
Build signals include CEC-capable HDMI drivers compiling under notifier-enabled and notifier-disabled Kconfig combinations. Runtime signals include CEC adapter registration, logical address assignment, successful message transmit/receive, accurate transmit error counters, and notifier association when enabled.
