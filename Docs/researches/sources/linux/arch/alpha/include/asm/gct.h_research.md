# Research: sources/linux/arch/alpha/include/asm/gct.h

## Purpose
This header defines the Alpha Galaxy Configuration Tree (GCT) node formats and search helper interface used to discover firmware-described hardware topology.

## Important APIs/data structures
- Scalar typedefs `gct_id` and `gct6_handle`.
- `gct6_node`: core node record with ownership, relationship, type/subtype, flags, firmware metadata, and checksum/magic.
- `gct6_search_struct`: search filter plus callback (`type`, `subtype`, `callout`).
- Constants `GCT_NODE_MAGIC`, `GCT_TYPE_HOSE`, `GCT_SUBTYPE_IO_PORT_MODULE`.
- `GCT_NODE_PTR(off)`: converts a handle/offset into a node pointer using `hwrpb->frut_offset`.
- `gct6_find_nodes(...)`: external search routine.

## Control flow
The header itself is declarative. It sets up a tree-walking/search contract where callers provide a start node and search descriptor, and the implementation invokes callbacks on matching nodes.

## Dependencies
- Relies on `hwrpb` and the FRU/GCT area defined in `asm/hwrpb.h`.
- Needs base integer types and an implementation of `gct6_find_nodes`.

## Integration points
- Used by Alpha platform-discovery code to locate hoses and I/O modules described by firmware.
- Bridges firmware configuration data structures to kernel platform setup.

## Risks
- The `GCT_NODE_PTR` macro assumes valid offsets relative to the HWRPB FRU table; invalid firmware data would produce unsafe pointers.
- The node format is firmware ABI and must not drift.

## Test/build signals
- Build signal is successful topology/discovery code compilation.
- Runtime signal is correct enumeration of expected GCT node types on Galaxy-class systems.
