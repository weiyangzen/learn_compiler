# Research: sources/linux/drivers/base/property.c

## Purpose
This file is the driver-core implementation of the unified firmware property API. It provides a common access layer over Device Tree, ACPI, software nodes, and secondary firmware nodes so drivers can query properties and graph relationships without hard-coding a firmware backend.

## Important APIs/data structures
The central abstraction is `struct fwnode_handle`, including its optional `secondary` chain and its backend-specific operation table accessed through `fwnode_call_*_op()` macros.

The file implements broad API families:
`device_property_*()` wrappers over `dev_fwnode(dev)`,
typed property readers like `fwnode_property_read_u32_array()` and `fwnode_property_read_string()`,
string matching helpers,
reference parsing via `fwnode_property_get_reference_args()` and `fwnode_find_reference()`,
tree navigation helpers like `fwnode_get_parent()` and `fwnode_get_next_child_node()`,
availability and child-count queries,
DMA, PHY, I/O mapping, and IRQ helpers,
graph traversal helpers for endpoints and remote connections,
and connection match helpers `fwnode_connection_find_match()` and `fwnode_connection_find_matches()`.

## Control flow
Most functions follow the same pattern: validate the fwnode, try the primary node’s backend op, and if the backend reports `-EINVAL` or the property is absent, fall back to `fwnode->secondary`. This makes secondary software nodes or mixed firmware descriptions transparent to consumers.

Navigation helpers either return referenced nodes with refcounts transferred to the caller or iterate while dropping prior references. Graph helpers walk endpoints, parse port and endpoint IDs, resolve remote endpoints or parents, and optionally filter out disabled devices.

Connection matching tries graph-based connections first, then named-reference properties. That lets a single API find peer devices regardless of whether the firmware expresses relationships as media-graph links or generic references.

## Dependencies
This file depends on `include/linux/property.h`, OF support, PHY helpers, firmware-node backend ops supplied by ACPI/OF/software-node implementations, and generic driver-core devices.

## Integration points
This is a foundational driver-core layer used across many subsystems. Network drivers rely on PHY mode and IRQ helpers, media and display code use graph traversal, generic device code uses property readers, and match-data consumers use `device_get_match_data()`. The early `__dev_fwnode()` wrappers decide whether a device’s OF node or generic fwnode should be treated as authoritative.

## Risks
The behavior is intentionally polymorphic, so subtle backend differences surface here. Fallback to `secondary` only occurs for some result classes, not all failure codes, which affects precedence semantics. Reference and graph helpers are refcount-sensitive; callers must release returned nodes correctly. Because the API hides firmware origin, debugging unexpected property precedence can be nontrivial.

## Test/build signals
Build signals are the long list of exported symbols and `CONFIG_OF` conditionals. Useful validation targets are mixed primary/secondary property resolution, array-count and read semantics, graph endpoint filtering for disabled devices, IRQ name lookup via `interrupt-names`, and connection matching across both graph and reference-based descriptions.
