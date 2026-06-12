# Research: sources/linux/tools/testing/selftests/mm/map_fixed_noreplace.c

## Purpose
This selftest validates `MAP_FIXED_NOREPLACE` collision behavior. It confirms that fixed mappings fail when they overlap existing VMAs and succeed when they are merely adjacent.

## Important APIs/data structures
The test uses `mmap()`, `munmap()`, `sysconf(_SC_PAGE_SIZE)`, and kselftest reporting. `find_base_addr()` reserves and frees a five-page range to get a candidate address. `dump_maps()` prints `/proc/<pid>/maps` through `system()` on unexpected failures.

## Control flow
`main()` sets a nine-result plan, finds a free base, maps and unmaps a five-page probe, then creates a three-page mapping in the middle of the five-page area. It then attempts exact, contained, end-overlap, and start-overlap mappings that must fail, followed by one-page mappings adjacent to the occupied range that must succeed. Finally it unmaps the whole region.

## Dependencies
The file depends on kernels supporting `MAP_FIXED_NOREPLACE` and on standard anonymous private mappings. It includes `kselftest.h` for pass/fail accounting.

## Integration points
It is a standalone mm selftest focused on one mmap flag. Its observable integration with the rest of the suite is kselftest status plus optional `/proc/<pid>/maps` dump diagnostics on unexpected behavior.

## Risks
The test assumes the address returned by the reservation remains available until the fixed tests run. Concurrent address-space changes from libraries or signal handlers are unlikely but could invalidate the reserved hole. Older kernels lacking the flag can fail rather than skip.

## Test/build signals
The plan is nine checks. Passing signals include successful initial fixed mapping, expected failures for overlaps, expected success for adjacency, and successful final unmap.
