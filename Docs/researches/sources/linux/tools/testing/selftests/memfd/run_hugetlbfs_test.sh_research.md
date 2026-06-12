# Research: sources/linux/tools/testing/selftests/memfd/run_hugetlbfs_test.sh

## Purpose
This wrapper prepares enough free huge pages to run memfd hugetlbfs variants, executes both the main memfd test and FUSE race test in hugetlbfs mode, and restores the previous huge page count when it changed it.

## Important APIs/Data Structures
It reads `HugePages_Free` from `/proc/meminfo`, reads/writes `/proc/sys/vm/nr_hugepages`, uses `hpages_test=8`, skip code `4`, and invokes `./memfd_test hugetlbfs` plus `./run_fuse_test.sh hugetlbfs`.

## Control Flow
The script checks free huge pages. If fewer than eight are free, it requires root, drops caches, increases `nr_hugepages`, and rereads availability. If still insufficient, it restores any changed huge page count and skips. Otherwise it runs the hugetlbfs tests and restores `nr_hugepages` afterward if needed.

## Dependencies
It depends on root permissions when huge pages must be allocated, hugetlb support, procfs, the memfd binaries/wrappers, and enough system memory to reserve huge pages.

## Integration Points
Registered as a memfd `TEST_PROGS`, it extends the normal memfd suite to `MFD_HUGETLB` behavior by passing the mode argument consumed by `common.c` users.

## Risks
The insufficient-pages error prints `$needpgs`, which is not defined; this affects diagnostics only. If a test aborts before final restoration, huge page counts may remain changed. Huge page allocation can be disruptive on memory-constrained systems.

## Test/Build Signals
Skip means huge pages are unavailable or root is needed to allocate them. Pass requires both `memfd_test hugetlbfs` and `run_fuse_test.sh hugetlbfs` to exit successfully.
