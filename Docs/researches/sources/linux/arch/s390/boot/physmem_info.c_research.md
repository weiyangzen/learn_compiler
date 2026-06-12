# Research: sources/linux/arch/s390/boot/physmem_info.c

## Purpose
This file discovers physical memory topology for early boot and implements the decompressor-era physical allocator and reservation model. It tracks online ranges, selects a usable limit, reserves named regions, and supports both single-placement and chained top-down allocations before the main kernel allocator exists.

## Important APIs/Data Structures
Key state is struct physmem_info physmem_info, physmem_alloc_pos, and physmem_alloc_ranges. Exported functions include detect_max_physmem_end, detect_physmem_online_ranges, physmem_set_usable_limit, physmem_reserve, physmem_free, physmem_alloc_range, physmem_alloc, physmem_alloc_or_die, get_physmem_alloc_pos, and dump_physmem_reserved. Important helpers are __get_physmem_range_ptr, add_physmem_online_range, diag260, diag500_storage_limit, search_mem_end, __physmem_alloc_intersects, and __physmem_alloc_range.

## Control Flow
The file first determines the maximum physical end using DIAG 0x500, SCLP, or a binary tprot search, then populates online ranges using SCLP or DIAG 0x260. Once startup.c sets a usable cap, the allocator works top-down from physmem_alloc_pos, skipping reserved ranges and temporary secure-IPL certificate spans. Single allocations reserve exactly one slot per type, while chained allocations can split and preserve previous segments for repeated RR_* users such as RR_VMEM.

## Dependencies
It depends on asm physmem_info definitions, SCLP early memory discovery, UV limits, boot logging, the decompressor safe-offset model, and secure-IPL intersection checks from ipl_report.c.

## Integration Points
startup.c drives the overall sequence: reserve decompressor and initrd, detect maximum memory, set the usable limit, discover online ranges, and then use this allocator for the kernel image, amode31 area, vmem page tables, and saved IPL data. kaslr.c also depends on the reserved-range model and physmem_alloc_pos semantics for randomized placement.

## Risks
This file is central to all early memory safety. A bad range source, incorrect merge, missing reservation, or allocator bug can create overlapping allocations that corrupt the decompressor, the decompressed kernel, or firmware-provided report data. The top-down chaining logic for repeated allocations is especially subtle.

## Test/Build Signals
The strongest runtime signals are the boot_debug dumps of detected ranges, reservations, and allocation decisions, plus successful completion of startup without OOM. The die_oom path is also intentionally verbose, which makes allocator failures diagnosable from early console output.
