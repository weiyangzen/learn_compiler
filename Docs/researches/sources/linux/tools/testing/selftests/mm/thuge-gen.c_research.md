# Research: sources/linux/tools/testing/selftests/mm/thuge-gen.c

## Purpose
This program tests explicit hugepage size selection for `mmap()` and System V `shmget()`. It verifies that available hugepage pools are consumed by the expected number of pages for each supported size.

## Important APIs/data structures
Global `page_sizes[]` and `num_page_sizes` store detected hugepage sizes with enough free pages. Helpers include `ilog2()`, `show()`, `read_free()`, `test_mmap()`, `test_shmget()`, and `find_pagesizes()`. It uses `MAP_HUGETLB`, `MAP_HUGE_SHIFT`, `SHM_HUGETLB`, and `SHM_HUGE_SHIFT` encodings.

## Control flow
`main()` prints a kselftest header, discovers usable hugepage sizes from `/sys/kernel/mm/hugepages`, checks `shmmax`, sets a plan, tests `mmap()` for each size and the default size, tests a non-huge `shmget()` baseline, then tests huge `shmget()` for each size and the default huge size.

## Dependencies
It depends on pre-reserved huge pages, hugetlb sysfs, `/proc/sys/kernel/shmmax`, System V shared memory, `vm_util.h`, and `kselftest.h`. On x86_64 it requires 1 GiB pages to be available or skips with a boot-parameter hint.

## Integration points
`run_vmtests.sh` invokes it as `./thuge-gen` under the `hugetlb` category after adjusting shm limits and hugepage availability. It complements other hugetlb selftests by covering hugepage size encoding in both mmap and shm APIs.

## Risks
The test consumes reserved huge pages and assumes no parallel users change free counts. It can require root for `shmget()` huge pages and skips when shmmax is too small. The fixed `NUM_PAGESIZES` bound assumes at most five hugepage sysfs sizes.

## Test/build signals
Build success requires hugetlb constants and vm utility helpers. Runtime pass means `before - after == NUM_PAGES` for huge mappings, while base-page shmget is allowed not to change hugepage counters. Skips report insufficient pages, too-small shmmax, missing 1 GiB pages on x86_64, or root requirements.
