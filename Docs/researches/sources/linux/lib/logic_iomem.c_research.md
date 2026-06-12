# Research: sources/linux/lib/logic_iomem.c

## Purpose
This file implements logical indirect IOMEM support: it lets test or emulated memory regions supply operation callbacks behind synthetic `ioremap()` addresses and raw I/O helpers.

## Important APIs/Data Structures
- `struct logic_iomem_region` records a resource and region-level map ops.
- `struct logic_iomem_area` records mapped-area ops and private data.
- `logic_iomem_add_region()` registers a resource-backed logical IOMEM region.
- Overridden `ioremap()` maps a registered resource through callbacks and returns a biased synthetic address.
- `iounmap()`, `__raw_read*`, `__raw_write*`, `memset_io()`, `memcpy_fromio()`, and `memcpy_toio()` dispatch to area operations or fallback implementations.

## Control Flow
- Region registration validates resource type, requests the resource under `iomem_resource`, and appends it to `regions_list` under a mutex.
- `ioremap()` searches registered regions for a containing physical range, asks the region ops to map it into a free slot, and encodes slot index plus offset into a biased pointer.
- `get_area()` decodes synthetic addresses and checks the mapped slot.
- Raw reads/writes and memcpy/memset helpers dispatch to callbacks when an area is recognized; otherwise fallback helpers warn or delegate depending on configuration.
- `iounmap()` calls an optional unmap callback and clears the mapped slot under the mutex.

## Dependencies
- Includes Linux types/slab/logic_iomem and architecture I/O headers.
- Depends on resource management, `iomem_resource`, mutex/list primitives, and optional `CONFIG_INDIRECT_IOMEM_FALLBACK`.

## Integration Points
- Provides exported I/O entry points for architectures or test environments that emulate MMIO without direct physical mappings.
- Integrates with callers that already use normal `ioremap()` and raw I/O APIs, making logical regions transparent after registration.

## Risks
- The synthetic address encoding depends on pointer width, `IOREMAP_BIAS`, and `AREA_SHIFT`; overlap with real addresses would be serious.
- Mapped slots are global and finite; leaks in `iounmap()` can exhaust `MAX_AREAS`.
- Fallback behavior differs by configuration, so invalid accesses may warn, return all-ones data, or hit real architecture I/O.

## Test/Build Signals
- Build signal: exported I/O symbols compile for configurations using logical IOMEM.
- Runtime signal: registering a region, mapping it, performing raw and bulk I/O, and unmapping calls the supplied callbacks with expected offsets and sizes.
