# Research: sources/linux/drivers/acpi/glue.c

## Purpose
This file provides the ACPI-to-physical-device binding layer. It tracks bus-type-specific companion lookup logic, associates Linux devices with ACPI namespace nodes, creates sysfs links between them, and dispatches bus-specific setup and teardown hooks.

## Important APIs/Data Structures
- `register_acpi_bus_type()` and `unregister_acpi_bus_type()` manage a global list of `struct acpi_bus_type` providers.
- `acpi_find_child_device()` and `acpi_find_child_by_adr()` locate ACPI child objects by `_ADR`, with scoring rules for duplicate matches.
- `acpi_bind_one()` and `acpi_unbind_one()` create and remove the binding between a Linux device and an ACPI companion.
- `acpi_device_notify()` and `acpi_device_notify_remove()` are the orchestration entry points used when physical devices appear or disappear.
- Internal helper `struct find_child_walk_data` plus `check_one_child()` implement duplicate-child resolution.

## Control Flow
- Bus types register match/find-companion callbacks into `bus_type_list`.
- When a Linux device is announced, `acpi_device_notify()` first tries to bind an already assigned ACPI companion; if none is present it asks the matching bus-type provider to find one.
- `acpi_bind_one()` takes references on both sides, inserts a `physical_node` record into the ACPI device's sorted list, sets `ACPI_COMPANION` if needed, and creates sysfs links in both directions.
- Post-bind, the function dispatches either bus-specific setup (`type->setup()`), PCI ACPI setup, platform PMSI configuration, or the ACPI scan handler's `bind()` callback.
- Removal runs the reverse order: bus-specific cleanup or handler `unbind()`, then `acpi_unbind_one()`.

## Dependencies
- Generic device core, sysfs link management, ACPI device model, PCI ACPI helpers, PMSI setup, and kernel rwsems/lists.
- `internal.h` for ACPI internals and scan-handler integration.

## Integration Points
- Any subsystem that wants ACPI companion lookup for a bus type plugs in through `struct acpi_bus_type`.
- Sysfs links `physical_node*` and `firmware_node` make the binding visible to userland and to generic firmware-node consumers.
- PCI and platform devices get extra ACPI-specific setup once the binding exists.

## Risks
- Duplicate `_ADR` objects are handled with heuristics around `_STA`, child presence, and platform IDs; firmware with ambiguous namespace layout may still bind imperfectly.
- Reference management is manual across both Linux device and ACPI device objects; leaks or double unbinds would be expensive here.
- `acpi_bind_one()` tolerates preexisting companions and mixed call paths, which makes the state machine subtle.

## Test/Build Signals
- Runtime logging reports bus-type registration and unregistration.
- Successful binding is visible through sysfs link creation and `Bound to device ...` debug output.
- Correct behavior is also implied when PCI/platform ACPI setup hooks run only after a valid companion has been established.
