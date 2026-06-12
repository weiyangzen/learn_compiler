# Research: sources/linux/tools/mm/thp_swap_allocator_test.c

## Purpose
`thp_swap_allocator_test.c` stress-tests whether 64KB transparent huge page swap-out can allocate swap slots without falling back and splitting. It repeatedly creates mTHP-backed memory, optionally mixes small folios, pages data out, and reports the kernel swpout fallback ratio.

## Important APIs/Data Structures
Important constants define memory sizes, alignments, DONTNEED totals, mTHP folio size, and sysfs stat paths for `swpout` and `swpout_fallback`. Helper functions are `aligned_alloc_mem()`, `random_madvise_dontneed()`, `random_swapin()`, and `read_stat()`.

## Control Flow
`main()` parses `-s` for a small-folio region and `-a` for aligned swap-in, allocates aligned memory, marks mTHP memory with `MADV_HUGEPAGE`, optionally marks small-folio memory with `MADV_NOHUGEPAGE`, warms both regions and pages them out, then runs 100 iterations. Each iteration samples sysfs counters, performs randomized swap-in and `MADV_DONTNEED`, pages regions out with `MADV_PAGEOUT`, reads counters again, and prints the fallback percentage.

## Dependencies
It depends on Linux `madvise()` extensions `MADV_HUGEPAGE`, `MADV_NOHUGEPAGE`, `MADV_DONTNEED`, and `MADV_PAGEOUT`, configured 64KB mTHP support, and sysfs THP stats under `/sys/kernel/mm/transparent_hugepage/hugepages-64kB/stats/`. The header comment expects a zRAM or similar swap device.

## Integration Points
The binary is built by `tools/mm/Makefile` and is used as a manual/kernel-mm regression helper for swap allocator behavior. It reports directly to stdout rather than using a TAP harness.

## Risks
The test changes memory pressure and swap activity on the host. It assumes the documented THP and swap setup; otherwise counters may remain zero or results may be misleading. The fallback percentage divides by `swpout_fallback_inc + swpout_inc`, so a zero increment would produce an invalid floating result.

## Test/Build Signals
Build signal is `make -C tools/mm thp_swap_allocator_test`. Runtime success is repeated lines with `Fallback percentage: 0.00%` under the configured zRAM/THP setup, with and without `-s`; `-a` changes swap-in alignment behavior.
