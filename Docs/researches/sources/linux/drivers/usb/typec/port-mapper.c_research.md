# Research: sources/linux/drivers/usb/typec/port-mapper.c

## Purpose
This file links ACPI-described USB Type-C connector devices with related USB/USB4 port devices that share the same physical location descriptor. It uses the component framework to bind matching devices as components of the Type-C connector device.

## Important APIs/Data Structures
- `typec_link_ports()` scans ACPI devices, builds a `component_match`, and registers a component master on a Type-C port.
- `typec_unlink_ports()` removes the component master.
- `typec_aggregate_bind()` and `typec_aggregate_unbind()` call `component_bind_all()` and `component_unbind_all()` against the connector.
- `struct each_port_arg` carries the current `typec_port` and accumulating match list during ACPI traversal.

## Control Flow
When a Type-C port is registered with an ACPI companion, `typec_link_ports()` iterates every ACPI device. `typec_port_match()` compares `_PLD` CRCs between the connector ACPI companion and each candidate. Matching fwnodes are added as component matches; USB3 ports with `usb4-host-interface` also add a USB4 matching function. If any match exists, a component master is added for the connector. Unlink removes the master during teardown.

## Dependencies
The implementation depends on ACPI device enumeration, the component framework, Thunderbolt/USB4 matching via `usb4_usb3_port_match()`, and the internal Type-C `class.h` definition of `struct typec_port`.

## Integration Points
It is called from Type-C connector registration/removal paths to let physically related USB, USB4, and connector devices coordinate through component binding. It relies on ACPI `_PLD` data and fwnode properties rather than explicit platform data.

## Risks
The matching heuristic is based on equal `pld_crc`, so incorrect or shared firmware location descriptors can bind unrelated devices. The comment notes a component-framework limitation: only one master per connector, so future non-USB components sharing `_PLD` may need framework changes. Non-ACPI systems are intentionally no-ops.

## Test/Build Signals
Build requires ACPI, component, Thunderbolt, and USB headers. Runtime signals are successful component bind/unbind on ACPI systems with matching `_PLD` USB port objects, and no registration attempt on connectors without an ACPI companion.
