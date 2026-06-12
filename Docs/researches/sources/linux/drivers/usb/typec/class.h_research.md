# Research: sources/linux/drivers/usb/typec/class.h

## Purpose
`class.h` is the internal data model for the USB Type-C class implementation. It defines the concrete device wrappers used by `class.c`, `bus.c`, mode selection, mux integration, and optional ACPI port mapping.

## Important APIs/Data Structures
- `struct typec_plug` stores plug device, SOP index, mode IDA, and altmode count.
- `struct typec_cable` stores cable device, plug type, identity, active/passive flag, PD revision, and SVDM version.
- `struct typec_partner` stores partner device, identity, accessory, mode IDA, PD/SVDM metadata, USB mode/capability, optional USB PD object, mode-selection state, and attach/deattach callbacks.
- `struct typec_port` stores connector device, Type-C roles, orientation, mode control flag, switch/mux/retimer handles, capabilities, operations, connector linkage, and associated USB2/USB3 devices.
- Helper macros convert `struct device *` to the relevant wrapper and test device types.

## Control Flow
- The header has no executable flow; it defines shared object layout.
- `class.c` owns allocation, registration, state updates, and release callbacks.
- `mode_selection.c` uses `struct typec_partner::sel`; port mapping uses `typec_link_ports()` and `typec_unlink_ports()` when ACPI is enabled.

## Dependencies
- Includes Linux device and public USB Type-C headers.
- Exposes class symbols `typec_mux_class`, `retimer_class`, and `typec_class`.
- Conditionally depends on `CONFIG_ACPI` for port linking declarations.

## Integration Points
- Internal common header for Type-C class, bus, mux, mode-selection, and ACPI port mapper code.
- Allows controller drivers to interact through public API while internal code maintains richer state.

## Risks
- Layout is private but shared across several Type-C core files; changing fields affects registration, sysfs, mode selection, and cleanup paths.
- Device type macros assume valid initialized `dev->type`.
- Partner attach/deattach callbacks have to tolerate USB devices appearing before Type-C partner registration.

## Test/Build Signals
- Validated by building Type-C core files that include it.
- Runtime validation is indirect through correct device type checks, clean registration/unregistration, partner USB-device linking, and mode-selection cleanup.
