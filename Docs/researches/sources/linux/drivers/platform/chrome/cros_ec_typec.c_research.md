# Research: sources/linux/drivers/platform/chrome/cros_ec_typec.c

## Purpose

This file implements the ChromeOS EC Type-C controller driver. It maps EC USB-PD and Type-C state into Linux Type-C ports, partners, cables, plugs, alt modes, USB role switches, muxes, and retimers, and it reacts to EC PD notifications to keep kernel Type-C state synchronized.

## Important APIs/Data Structures

- `struct cros_typec_data` stores driver-wide EC reference, port array, PD control command version, notifier/work item, and feature flags.
- `struct cros_typec_port` stores each Type-C port, partner/cable/plug handles, PD identities, switch/mux/retimer/role-switch handles, active mux state, alt modes, discovery flags, and partner PDO objects.
- `cros_typec_init_ports()` parses firmware child nodes, registers Type-C ports, obtains switch handles, registers default port alt modes, and allocates discovery buffers.
- `cros_typec_port_update()` queries `EC_CMD_USB_PD_CONTROL`, configures mux state, updates Type-C roles/orientation/partner state, and handles Type-C status events.
- `cros_typec_configure_mux()` maps EC mux flags into orientation switch, USB role switch, Type-C mux, retimer, and active alt-mode state.
- Discovery helpers handle SOP/SOP' identity, alt modes, cable/plug registration, VDM events, and partner PDO registration.

## Control Flow

- Probe allocates driver data, obtains the parent EC, discovers the highest supported `EC_CMD_USB_PD_CONTROL` version, reads EC Type-C feature flags, queries port count, initializes firmware-described ports, performs an initial update for every port, then registers for USB-PD notifications.
- Port initialization parses `power-role`, `data-role`, optional `try-power-role`, and USB2/USB3/USB4 properties. It registers the Linux Type-C port and local DP/TBT alt modes according to EC features.
- Notification callbacks flush and schedule `port_work`; the worker iterates every port and calls `cros_typec_port_update()`.
- Port updates query current PD control state, configure switches/muxes based on `EC_CMD_USB_PD_MUX_INFO`, update Type-C power/data/VCONN roles, add or remove partners, and process Type-C command events when supported.
- Status handling responds to hard reset by unregistering partner/cable state; handles SOP and SOP' discovery by reading `EC_CMD_TYPEC_DISCOVERY`; handles VDM reply/attention through helpers in `cros_typec_vdm.h`; and clears EC event bits with `EC_CMD_TYPEC_CONTROL`.
- Remove and suspend cancel work and unregister notifiers/ports; resume schedules a refresh.

## Dependencies

- Chrome EC command/protocol helpers and USB-PD notification API.
- Linux Type-C core, Type-C mux/switch/retimer APIs, USB role-switch API, USB PD identity/PDO helpers, DP and Thunderbolt alt-mode helpers.
- Local headers `cros_ec_typec.h`, `cros_typec_vdm.h`, and `cros_typec_altmode.h`.
- ACPI/OF child-node properties for port registration.

## Integration Points

- Parent Chrome EC supplies PD commands and feature discovery.
- Firmware child nodes bind Linux Type-C ports to physical mux, retimer, orientation switch, and USB role-switch devices.
- `cros_usbpd_register_notify()` delivers EC PD events that trigger port refresh.
- The Type-C class exposes port, partner, cable, plug, alt-mode, and power-delivery objects to userspace and other kernel consumers.

## Risks

- State synchronization is multi-layered: EC mux flags, PD control roles, Type-C partner state, role switch, mux, and retimer must be updated consistently.
- Missing switch handles are tolerated except for probe deferral, so some platforms may expose Type-C state without full mux control.
- Discovery event processing depends on partner registration ordering; SOP discovery without a partner is treated as an error.
- AP-driven alt-mode and mux-ack feature flags change behavior substantially and must match EC firmware expectations.
- Cleanup must unregister alt modes, PDO capabilities, partners, cables, plugs, switches, and ports in the right order to avoid stale Type-C objects.

## Test/Build Signals

- Build signal is the `cros-ec-typec` platform driver with ACPI ID `GOOG0014` and OF compatible `google,cros-ec-typec`.
- Runtime signals include Type-C class devices for each port, partner/cable/plug objects after connection, active DP/TBT/USB4 mux states, and warning logs for EC command or discovery failures.
- EC feature flags `EC_FEATURE_TYPEC_CMD`, `EC_FEATURE_TYPEC_MUX_REQUIRE_AP_ACK`, and `EC_FEATURE_TYPEC_REQUIRE_AP_MODE_ENTRY` determine key behavior and are useful validation points.
