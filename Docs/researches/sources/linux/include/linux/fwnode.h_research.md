# Research: sources/linux/include/linux/fwnode.h

## Purpose
This header defines the low-level firmware node abstraction used to present OF, ACPI, and software-node data through a common operations table. It is the base type for device property lookup, firmware graph traversal, DMA metadata, IRQ mapping, and supplier-consumer device links.

## Important APIs/Data Structures
`struct fwnode_handle` stores secondary node chaining, operations, associated device, supplier/consumer links, and flags. `struct fwnode_operations` includes reference management, availability, match data, DMA support, property readers, child traversal, reference-argument parsing, graph traversal, `iomap`, IRQ lookup, and link creation. `struct fwnode_link`, `struct fwnode_endpoint`, and `struct fwnode_reference_args` describe links, graph endpoints, and phandle-like references. Helper macros `fwnode_call_*_op()` safely dispatch optional operations.

## Control Flow
Providers initialize nodes with `fwnode_init()` and an ops table. Consumers call higher-level property APIs that dispatch through `fwnode_call_*_op()`. Device-link code tracks supplier and consumer lists and marks lifecycle flags such as initialized, visited, best-effort, and not-device.

## Dependencies
The header depends on bits, bitops, err helpers, lists, generic types, and forward declarations for `struct device`.

## Integration Points
It underpins firmware property APIs, GPIO/MDIO/graph consumers, device links, driver matching, DMA configuration, and IRQ discovery. OF, ACPI, and software-node implementations provide concrete ops.

## Risks
Optional ops can return `-ENXIO`, `-EINVAL`, `false`, or `NULL`; callers must distinguish unsupported from absent data. Link cycles and ignored links affect probe ordering. Flags are shared with device-link internals and should not be repurposed casually.

## Test/Build Signals
Build OF, ACPI, and software-node consumers. Runtime signals include property reads, graph endpoint traversal, supplier link creation, fw_devlink strict mode behavior, and probe ordering tests with missing or cyclic suppliers.
