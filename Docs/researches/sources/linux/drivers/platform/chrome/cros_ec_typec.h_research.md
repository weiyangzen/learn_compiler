# Research: sources/linux/drivers/platform/chrome/cros_ec_typec.h

## Purpose

This header defines the private data model for the ChromeOS EC Type-C driver. It describes supported local alt modes, driver-wide state, per-port state, and linked-list nodes used to track registered partner and plug alternate modes.

## Important APIs/Data Structures

- The alt-mode enum indexes DP, Thunderbolt, and USB4 support through `CROS_EC_ALTMODE_DP`, `CROS_EC_ALTMODE_TBT`, `CROS_EC_ALTMODE_USB4`, and `CROS_EC_ALTMODE_MAX`.
- `struct cros_typec_altmode_node` wraps a `struct typec_altmode *` with list linkage for partner or plug alt-mode cleanup.
- `struct cros_typec_data` stores the device, EC pointer, port count, PD control version, port array, notifier, work item, and feature flags for Type-C command support, mux acknowledgment, and AP-driven alt modes.
- `struct cros_typec_port` stores Type-C core handles, partner/cable/plug handles, PD identities, switch/mux/retimer/role-switch handles, active mux state, EC role/mux flags, local port alt modes, discovery flags, discovery buffer, alt-mode lists, and partner PD/PDO objects.

## Control Flow

- `cros_ec_typec.c` allocates `struct cros_typec_data` at probe and one `struct cros_typec_port` per firmware-described port.
- Per-port fields are progressively populated during port registration, connection updates, discovery events, mux configuration, and cleanup.
- The list heads in `struct cros_typec_port` own dynamically registered alt-mode nodes until partner or cable removal.

## Dependencies

- Linux list, notifier, workqueue, USB role-switch, Type-C, Type-C mux, Type-C retimer, Type-C altmode, and USB PD headers.
- Chrome EC protocol structures from `<linux/platform_data/cros_ec_proto.h>`.

## Integration Points

- This header is consumed by `cros_ec_typec.c` and local Type-C helper headers included by that file.
- Type-C framework handles stored here are the bridge between EC PD state and kernel Type-C objects.
- `struct cros_typec_port::typec_data` links each port back to driver-wide EC and feature state.

## Risks

- Many fields are lifecycle-owned by different subsystems; cleanup order in the C file must match the ownership model declared here.
- `ports[EC_USB_PD_MAX_PORTS]` bounds all EC-reported port indices; probe clamps port count but every port lookup must still validate indices.
- Discovery flags prevent duplicate registration; failing to reset them on disconnect or hard reset would leave stale identity/alt-mode state.
- `disc_data` is reused for SOP and SOP' discovery, so users must not keep transient pointers into it beyond parsing.

## Test/Build Signals

- Build success of `cros_ec_typec.c` validates all included Type-C/USB/EC type dependencies.
- Runtime validation comes from correctly populated Type-C ports, partners, cables, alt modes, role switches, mux state, and partner power-delivery capabilities.
