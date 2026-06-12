# Research: sources/linux/include/linux/ioport.h

## Purpose
This header defines the generic resource tree model used to describe, reserve, allocate, and walk I/O ports, memory ranges, IRQs, DMA channels, bus numbers, and related platform resources. It is the common resource accounting contract for drivers, PCI/PNP, memory management, and `/proc/iomem` style consumers.

## Important APIs/Data Structures
`struct resource` stores inclusive `start`/`end`, name, flags, descriptor, and parent/sibling/child tree links. Flags include resource types (`IORESOURCE_IO`, `MEM`, `IRQ`, `DMA`, `BUS`), attributes (`PREFETCH`, `READONLY`, `CACHEABLE`, `MEM_64`, `WINDOW`, `MUXED`, `EXCLUSIVE`, `BUSY`), and PNP/PCI-specific low bits. Descriptors include crash kernel, ACPI, persistent memory, device private memory, soft reserved, and CXL. `struct resource_constraint` plus `resource_alignf` describe allocation constraints.

## Control Flow
Resources are inserted, requested, released, adjusted, and removed from parent trees through functions such as `request_resource()`, `insert_resource()`, `allocate_resource()`, `adjust_resource()`, and `release_resource()`. Convenience macros request I/O or memory regions against global `ioport_resource` and `iomem_resource`. Inline helpers calculate sizes, types, containment, overlap, intersection, union, and assignment state. Walkers iterate system RAM, iomem descriptors, soft reservations, and memory resources.

## Dependencies
The header depends on argument-counting macros, bits, compiler helpers, min/max, and types. Some functions are conditional on memory hotremove or hotplug. `__ASSEMBLY__` excludes the C declarations.

## Integration Points
Drivers request MMIO and port ranges before mapping them. PCI, PNP, memory hotplug, devm resource management, `/dev/mem` exclusivity checks, and iomem mapping sanity checks all rely on these declarations. `interrupt.h` notes that IRQ trigger flags correspond to `IORESOURCE_IRQ_*` behavior bits.

## Risks
Resource ranges are inclusive; size and end calculations can underflow for zero sizes or overflow near address limits if misused. Callers must respect tree locking and ownership rules implemented outside this header. `IORESOURCE_UNSET` affects containment semantics. User-visible PCI resource flags should not be reordered.

## Test/Build Signals
Build tests should cover resource macros and devm wrappers. Runtime tests should cover overlapping requests, conflict reporting, resource walking, hotplug merge/release paths, exclusive iomem checks, and allocation with custom alignment constraints.
