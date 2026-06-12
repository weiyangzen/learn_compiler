# Research: sources/linux/include/linux/memblock.h

## Purpose
Declares the early-boot physical memory allocator and region registry. Memblock tracks available memory, reserved ranges, NUMA ownership, flags, and allocation limits before the full page allocator is online.

## Important APIs/Data Structures
- `enum memblock_flags` marks hotpluggable, mirrored, nomap, driver-managed, noinit, kernel, and KHO scratch regions.
- `struct memblock_region`, `struct memblock_type`, and `struct memblock` model region arrays for memory, reserved, and physmem.
- Region APIs include `memblock_add[_node]()`, `memblock_remove()`, `memblock_phys_free()`, `__memblock_reserve()`, mark/clear flag helpers, and overlap validation.
- Iteration macros cover memory, reserved, free, PFN, reverse, and NUMA-filtered ranges.
- Allocation APIs include physical and virtual memblock alloc variants, node-specific allocation, low allocation, panic-on-failure allocation, and bottom-up control.
- Query APIs report total/reserved sizes, DRAM start/end, reservation status, current limit, and PFN conversions.

## Control Flow
Architecture setup populates memblock with discovered RAM, reserves kernel/initrd/device ranges, applies limits and flags, then allocates early structures from memblock. Iterators feed zone setup and early memory tests. Later boot may discard memblock metadata depending on configuration.

## Dependencies
Depends on physical address types, NUMA node IDs, page/PFN helpers, GFP flags for metadata allocation, sequence output for memtest reporting, and architecture boot setup code.

## Integration Points
Central to architecture memory discovery, early allocator users, sparsemem setup, NUMA initialization, crash/handover scratch handling, and transition to buddy allocator-managed zones.

## Risks
Memblock runs before normal allocator safety nets; wrong reservations can overwrite kernel or firmware data. Region flags are semantic contracts for later MM code, especially `NOMAP`, hotplug, and driver-managed memory. Iteration macros use sentinel indices and must be initialized exactly as expected.

## Test/Build Signals
Build signals include architecture boot code and early MM users. Runtime validation should inspect boot memblock dumps, reserved range integrity, NUMA coverage validation, early allocation failures, memory limits, and successful transition to page allocator zones.
