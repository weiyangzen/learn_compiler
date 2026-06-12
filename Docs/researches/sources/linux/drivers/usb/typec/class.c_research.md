# Research: sources/linux/drivers/usb/typec/class.c

## Purpose
`class.c` implements the Linux USB Type-C connector class. It creates Type-C port, partner, cable, plug, and alternate-mode devices, exposes their sysfs attributes, manages role/orientation/mode state, links USB devices to partners, registers the Type-C bus and mux/retimer classes, and provides exported APIs for Type-C controller drivers.

## Important APIs/Data Structures
- Internal objects are `struct typec_port`, `struct typec_partner`, `struct typec_cable`, and `struct typec_plug` from `class.h`, plus `struct altmode` from `bus.h`.
- Exported APIs include `typec_register_port()`, `typec_unregister_port()`, `typec_register_partner()`, `typec_unregister_partner()`, cable/plug registration helpers, altmode registration helpers, `typec_set_*()` role/orientation/mode helpers, firmware capability parsing, and PD/SVDM helpers.
- Device types include `typec_port_dev_type`, `typec_partner_dev_type`, `typec_cable_dev_type`, `typec_plug_dev_type`, and altmode device types for port, partner, and plug.
- Sysfs attributes cover identity VDOs, product type, PD revision, USB mode/capability, altmode active/priority, power/data roles, preferred role, port type, vconn source, supported accessories, and orientation.

## Control Flow
- `typec_init()` registers the Type-C bus, `typec_mux_class`, `retimer_class`, and `typec_class`, then initializes ACPI port mapping. Exit unregisters these in reverse.
- Port registration parses capability, gets optional switch/mux/retimer handles, initializes role/orientation state, names the connector as `portN`, adds sysfs groups, links ACPI ports, and optionally registers USB Power Delivery capability.
- Partner registration creates a child device under a port, initializes identity/PD/SVDM state, links existing USB devices through `typec_partner_attach()`, and exposes partner attributes.
- Altmode registration allocates `struct altmode`, assigns an ID from the parent's IDA, builds per-altmode groups, links port/partner/plug equivalents when available, and registers devices on the Type-C bus.
- Setter APIs update cached state, program switch/mux/retimer where relevant, and emit `KOBJ_CHANGE` uevents.

## Dependencies
- Depends on driver core, sysfs, IDA, mutexes, USB Type-C public headers, USB PD identity helpers, optional ACPI port mapper, `bus.c`, `mux.c`, and retimer support.
- Controller drivers provide `struct typec_capability`, `struct typec_operations`, fwnodes, and optional PD/PDO metadata.

## Integration Points
- This is the central API surface for Type-C controller drivers such as `anx7411.c` and `hd3ss3220.c`.
- It exposes class devices under `/sys/class/typec` and alternate-mode devices on the `typec` bus.
- It discovers and stores mux/switch/retimer handles through fwnode graph relationships.
- It links USB devices to Type-C partners through `struct typec_connector` attach/deattach callbacks.

## Risks
- Sysfs store methods can invoke driver callbacks for role, data-role, power-role, port-type, vconn, and USB mode changes; controller drivers must serialize hardware state correctly.
- Many state transitions depend on fwnode and parent-device topology being correct.
- Altmode priority manipulation updates sibling priorities and must remain consistent with mode-selection logic.
- Object lifetime is spread across device core references, IDA IDs, fwnode references, and manually released mux/retimer handles.

## Test/Build Signals
- Core build requires Type-C, mux, retimer, PD, and optional ACPI pieces to compile together.
- Runtime signals include `/sys/class/typec/port*` creation, role/orientation attributes, partner/cable/plug child devices, alternate-mode sysfs entries, uevents on state change, and successful teardown without leaked devices.
- Good tests exercise registration/unregistration, role swaps, orientation changes, cable and plug identity updates, altmode activation, priority changes, and userspace writes to writable attributes.
