# Research: sources/linux/drivers/platform/chrome/cros_typec_switch.c

## Purpose
This platform driver exposes Chrome EC controlled Type-C mode switches and retimers through the Linux Type-C mux and retimer frameworks. The EC treats both as mux indexes, and this driver translates framework set operations into EC Type-C control commands.

## Important APIs/Data Structures
`struct cros_typec_switch_data` holds the parent device, EC pointer, and per-port table. `struct cros_typec_port` stores port number, mode-switch handle, retimer handle, and backpointer. Core helpers include `cros_typec_configure_mux`, `cros_typec_mode_switch_set`, `cros_typec_retimer_set`, and child-node registration helpers.

## Control Flow
Probe gets the EC pointer from the parent and scans firmware child nodes. Each child `_ADR` becomes the EC port index. Nodes with `retimer-switch` register a Type-C retimer using mux index 1; nodes with `mode-switch` register a Type-C mux using index 0.

When Type-C core requests a state change, the driver maps `TYPEC_STATE_SAFE`, `TYPEC_STATE_USB`, and DP modal states into EC `USB_PD_MUX_*` flags. It clears the appropriate mux-done event, sends `TYPEC_CONTROL_COMMAND_USB_MUX_SET`, then polls `EC_CMD_TYPEC_STATUS` for `PD_STATUS_EVENT_MUX_0_SET_DONE` or `PD_STATUS_EVENT_MUX_1_SET_DONE` for up to one second.

## Dependencies
The file depends on ACPI child-node addressing, firmware node properties, Chrome EC Type-C control/status commands, Type-C mux and retimer frameworks, jiffies timeouts, and DP pin assignment macros.

## Integration Points
The driver binds to ACPI `GOOG001A`. It is consumed by Type-C altmode/orientation code through standard mux and retimer registration APIs, while all physical state changes go through the Chrome EC.

## Risks
Only safe, USB, and DisplayPort states are recognized; other altmodes return `-EOPNOTSUPP`. Event polling can time out if EC firmware fails to set completion bits. Child-node `_ADR` values must fit `EC_USB_PD_MAX_PORTS`, and duplicate indices would overwrite the per-port pointer. Error unwinding unregisters already-created switches.

## Test/Build Signals
Build with Type-C mux, retimer, ACPI, and Chrome EC command support. Test firmware child-node parsing, mode-switch and retimer registration, DP pin D USB co-enablement, EC command failures, mux-done timeout, invalid port indices, and remove cleanup.
