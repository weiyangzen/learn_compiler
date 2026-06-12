# Research: sources/linux/arch/x86/pci/bus_numa.h

## Purpose
This header defines the small shared data model used by x86 native PCI host-bridge probing code to describe root buses, their NUMA/link affinity, and the resource windows attached to each root.

## Important APIs/Data Structures
- `struct pci_root_res` wraps a `struct resource` in a list node.
- `struct pci_root_info` stores a root-bus list node, a short printable name, a list of `pci_root_res` entries, the bus-number resource, and integer `node` and `link` attributes.
- `extern struct list_head pci_root_infos` exposes the global registry.
- `alloc_pci_root_info()` and `update_res()` are the public helper APIs implemented in `bus_numa.c`.

## Control Flow
This file has no runtime logic itself. Its structures are populated by platform-specific bridge discovery code such as AMD or Broadcom paths, then consumed by generic x86 PCI code to provide bus resources and NUMA affinity during root-bus enumeration.

## Dependencies
- Assumes Linux list and resource definitions are available through includers.
- Depends on `resource_size_t`, `struct resource`, and `struct list_head` from the kernel headers included by the C files that use it.

## Integration Points
- Shared by `amd_bus.c`, `broadcom_bus.c`, and `bus_numa.c`.
- Its `pci_root_info` layout is the data contract for `x86_pci_root_bus_node()` and `x86_pci_root_bus_resources()`.

## Risks
- The `name[12]` buffer is intentionally small and relies on callers formatting short bus labels.
- The comment about transparent sub-buses implies assumptions about downstream resource handling that are not enforced in the type system.
- Because the structures are minimal, semantic mistakes by callers are easy: nothing in the header prevents duplicate bus ranges, conflicting links, or malformed resources.

## Test/Build Signals
- Header correctness is reflected by successful compilation of the native host-bridge discovery files that include it.
- The exposed API surface is intentionally narrow: one global list plus allocation/update helpers.
- The presence of `node` and `link` fields is a build-time signal that x86 PCI resource discovery tracks topology, not just apertures.
