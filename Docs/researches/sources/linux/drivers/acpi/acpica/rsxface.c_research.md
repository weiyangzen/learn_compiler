# Research: sources/linux/drivers/acpi/acpica/rsxface.c

## Purpose
`rsxface.c` exposes the public ACPICA resource-manager interfaces. It validates caller inputs, routes requests to the internal method/conversion helpers, provides a utility to normalize address resources to 64-bit form, and offers resource-template walking helpers.

## Important APIs/Data Structures
- Public getters/setters: `acpi_get_irq_routing_table`, `acpi_get_current_resources`, `acpi_get_possible_resources`, `acpi_set_current_resources`, `acpi_get_event_resources`.
- Utility APIs: `acpi_resource_to_address64`, `acpi_get_vendor_resource`, `acpi_walk_resource_buffer`, `acpi_walk_resources`.
- Private helpers: `acpi_rs_validate_parameters` and `acpi_rs_match_vendor_resource`.
- Uses `acpi_handle`, `struct acpi_buffer`, `struct acpi_namespace_node`, `struct acpi_resource`, `struct acpi_vendor_uuid`, and `struct acpi_vendor_walk_info`.

## Control Flow
- Most public entry points first validate the device handle and caller buffer via `acpi_rs_validate_parameters`, which insists on a real ACPI device node and a valid buffer contract.
- Resource getters then delegate to the corresponding `rsutils.c` method wrapper for `_PRT`, `_CRS`, `_PRS`, or `_AEI`; `_SRS` uses the setter path.
- `acpi_resource_to_address64` switches on resource type and either copies 16-bit/32-bit address fields into a 64-bit struct field-by-field or memcpy-copies an existing 64-bit descriptor.
- `acpi_get_vendor_resource` uses `acpi_walk_resources` to scan a resource template and stops early when `acpi_rs_match_vendor_resource` finds a vendor UUID/subtype match.
- `acpi_walk_resource_buffer` iterates an already-decoded list until `END_TAG` or buffer end and lets the user callback terminate the walk with `AE_CTRL_TERMINATE`.

## Dependencies
- Delegates method execution and conversion to `rsutils.c`.
- Depends on internal resource list shape produced by `rscreate.c` and `rslist.c`.
- Uses ACPICA handle validation, buffer validation, and namespace helpers from the core subsystem.

## Integration Points
- This is the outward-facing API surface for the resource-manager subset.
- Exported symbols make it callable from other ACPICA and kernel code paths.
- Vendor matching relies on vendor descriptor layout established in `rsmemory.c`.

## Risks
- Parameter validation enforces device-node type strictly, so callers cannot use arbitrary namespace objects.
- `acpi_walk_resource_buffer` trusts the provided internal buffer shape; a malformed length field can still abort the walk.
- Vendor-resource matching only inspects typed vendor descriptors with enough bytes for subtype plus UUID; opaque vendor data beyond that is not interpreted.

## Test/Build Signals
- Multiple functions are exported with `ACPI_EXPORT_SYMBOL`.
- No file-local tests are present; build and runtime confidence come from successful public API use, callback walks, and correct status propagation.
