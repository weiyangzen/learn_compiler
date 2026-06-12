# Research: sources/linux/drivers/nvdimm/badrange.c

## Purpose
This file manages libnvdimm bad physical address ranges and converts them into block-layer badblocks for persistent-memory namespaces. It tracks bad ranges discovered during NVDIMM bus initialization, supports forgetting repaired ranges, and populates namespace-local bad sector maps.

## Important APIs/data structures
The public APIs are `badrange_init()`, `badrange_add()`, `badrange_forget()`, and `nvdimm_badblocks_populate()`. They operate on `struct badrange`, which owns a spinlock and list of `struct badrange_entry` items containing `start` and `length`. Conversion targets `struct badblocks`, and namespace boundaries are passed as `struct range`.

Internal helpers include `add_badrange()`, `append_badrange_entry()`, `alloc_and_append_badrange_entry()`, `set_badblock()`, `__add_badblock_range()`, and `badblocks_populate()`.

## Control flow
`badrange_init()` initializes the list and spinlock. `badrange_add()` takes the lock and adds or updates a range; duplicates are detected by matching start address, while overlaps are intentionally left for later conversion. Allocation is performed outside the lock in `add_badrange()` and then appended under lock.

`badrange_forget()` removes a cleared physical interval. It walks the list under lock and handles no-overlap, full deletion, head trim, tail trim, and split cases. `nvdimm_badblocks_populate()` validates that the region is PMEM, walks to the NVDIMM bus, takes the bus guard, and calls `badblocks_populate()` to intersect global bad ranges with the namespace range and add sector-aligned badblocks.

## Dependencies
The file depends on libnvdimm structures, `badblocks`, range helpers, spinlocks, list manipulation, device logging, and NVDIMM bus locking through `guard(nvdimm_bus)`. It includes local `nd-core.h` and `nd.h` for region/bus helpers.

## Integration points
NVDIMM bus discovery records bad ranges with `badrange_add()`. Namespace or region setup calls `nvdimm_badblocks_populate()` to translate global physical bad ranges into namespace-local 512-byte sectors. Repair or clear operations call `badrange_forget()` to remove known-good intervals.

## Risks
Overlapping ranges are not normalized when added, so conversion must tolerate duplicates and overlaps. `badrange_forget()` split handling uses `GFP_NOWAIT` and does not check the allocation result, so a failed split allocation can lose the right-side remainder while preserving the left side. Sector conversion rounds end sectors up for partial sectors and chunks huge badblock counts to `INT_MAX`.

## Test/build signals
The file is included in `libnvdimm.o` whenever `CONFIG_LIBNVDIMM` builds. Runtime signals include debug logs for found bad ranges, `dev_info_once()` if `badblocks_set()` fails, and namespace badblocks reflecting expected intersections after adding or forgetting ranges.
