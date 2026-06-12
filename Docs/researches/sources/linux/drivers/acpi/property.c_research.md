# Research: sources/linux/drivers/acpi/property.c

## Purpose
This file implements ACPI `_DSD` property handling and projects ACPI device/data nodes into the generic firmware-node (`fwnode`) API. It parses device properties, hierarchical data subnodes, property references, graph endpoints, and typed property reads used by many subsystems.

## Important APIs/Data Structures
- `prp_guids[]`, `ads_guid`, and `buffer_prop_guid` define the accepted `_DSD` GUID namespaces.
- `struct acpi_device_properties` stores one parsed GUID-scoped property package.
- `struct acpi_data_node` represents non-device child nodes surfaced through `fwnode`.
- Core parse helpers are `acpi_extract_properties()`, `acpi_enumerate_nondev_subnodes()`, `acpi_data_add_buffer_props()`, and `acpi_nondev_subnode_extract()`.
- Lookup/read helpers include `acpi_dev_get_property()`, `acpi_node_prop_get()`, `__acpi_node_get_property_reference()`, and `acpi_node_prop_read()`.
- `acpi_device_fwnode_ops` and `acpi_data_fwnode_ops` expose the generic firmware-node operations table.

## Control Flow
- `acpi_init_properties()` initializes property/subnode lists, evaluates `_DSD`, parses recognized GUID packages into internal lists, optionally derives `compatible`, enumerates nested data nodes, and ties data nodes back to ACPI handles.
- Property validation accepts scalar integers, strings, references, or packages of those primitive types. Buffer-backed property indirection is handled by evaluating named objects into buffers and rewriting the property package in memory.
- Reference parsing supports direct references, path strings, or mixed reference-plus-argument packages, yielding `struct fwnode_reference_args`.
- Child-node iteration combines both ACPI namespace child devices and synthetic ACPI data nodes, enabling graph and property walkers to see a unified tree.
- Graph helpers treat data nodes with `port`/`endpoint` naming plus `reg` properties as graph objects and resolve `remote-endpoint` references accordingly.

## Dependencies
- Depends on the ACPI namespace/device core, generic `fwnode` infrastructure, and internal Apple property extraction hooks.
- Uses ACPI AML evaluation heavily to dereference embedded packages and external buffer objects.

## Integration Points
- This file is the main bridge from ACPI firmware descriptions to device-property consumers written against the device property / `fwnode` APIs.
- Subsystems such as media graph routing, GPIO consumers, IOMMU/property parsers, and DMA helpers rely on these exported `fwnode` operations rather than ACPI-specific code.
- `is_acpi_device_node()` and `is_acpi_data_node()` are exported type checks for callers using generic firmware nodes.

## Risks
- `_DSD` is flexible and firmware quality varies; malformed nested packages, mixed GUID usage, or invalid references can silently drop properties/subnodes.
- Data-node lifetime management is nontrivial: attached ACPI handle data, synthetic packages, and buffer allocations must all be untied and freed in the right order.
- The code intentionally accepts some GUID/property combinations beyond the spec for compatibility, which can mask firmware-spec violations.

## Test/Build Signals
- The file exports multiple symbols and full `fwnode_operations` tables, so regressions ripple into many drivers.
- Useful runtime signals include missing `compatible` on `PRP0001` devices, failed `_DSD` evaluation, and graph/reference parsing errors.
- Coverage should include scalar reads, one-element arrays, buffer-backed byte arrays, nested subnodes, and graph endpoint traversal.
