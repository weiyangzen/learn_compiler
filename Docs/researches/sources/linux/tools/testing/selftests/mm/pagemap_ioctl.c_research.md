# Research: sources/linux/tools/testing/selftests/mm/pagemap_ioctl.c

## Purpose
This selftest validates the `/proc/self/pagemap` `PAGEMAP_SCAN` ioctl. It focuses on page-category reporting, dirty/write tracking through async userfaultfd write-protection, `walk_end` behavior, huge-page and hugetlb coverage, unmapped ranges, file mappings, `mprotect()` interactions, concurrent write/reset races, and zero-PFN reporting.

## Important APIs/data structures
The central wrappers are `pagemap_ioctl()` and `pagemap_ioc()`, which fill `struct pm_scan_arg` and issue `ioctl(pagemap_fd, PAGEMAP_SCAN, &arg)`. Test expectations are expressed through `struct page_region` ranges and category masks such as `PAGE_IS_WRITTEN`, `PAGE_IS_PRESENT`, `PAGE_IS_FILE`, `PAGE_IS_PFNZERO`, and `PAGE_IS_HUGE`. Userfaultfd setup is encapsulated by `init_uffd()`, `wp_init()`, `wp_addr_range()`, and `wp_free()`, using `UFFDIO_REGISTER`, `UFFDIO_WRITEPROTECT`, `UFFD_FEATURE_WP_ASYNC`, and related feature flags.

## Control flow
`main()` initializes userfaultfd, opens `/proc/self/pagemap`, sets a 117-test kselftest plan, then runs a sequence of focused scenarios. `sanity_tests_sd()` checks argument validation, dirty-bit scanning, limited vector handling, repeated scans, and `walk_end`. `base_tests()` runs common dirty tracking checks on normal, large, THP, hugetlb, shmem-hugetlb, and file-backed mappings. Additional flows cover `hpage_unit_tests()`, `unmapped_region_tests()`, `test_simple()`, `sanity_tests()`, `mprotect_tests()`, `transact_test()`, `userfaultfd_tests()`, and `zeropfn_tests()`.

## Dependencies
The file depends on Linux UAPI headers for pagemap scanning, userfaultfd, memfd, hugetlb, and System V shared memory. It also relies on `vm_util.h` helpers such as `read_pmd_pagesize()`, `detect_huge_zeropage()`, and page-touch helpers, plus `kselftest.h` reporting. The runtime kernel must expose `PAGEMAP_SCAN` and async UFFD write-protection features or the test skips early.

## Integration points
It is launched by `run_vmtests.sh` under the `pagemap` category as `./pagemap_ioctl`. The test probes kernel mm code paths for pagemap scanning, soft-dirty/write-protect accounting, THP/hugetlb category aggregation, file VMA category reporting, and concurrent page-fault/write-protect synchronization.

## Risks
The test is sensitive to kernel feature availability, huge-page configuration, userfaultfd restrictions, and architecture-specific page sizes. The concurrent transaction test deliberately permits duplicate observations but treats missing updates as failures, so scheduler and fault timing affect only the tolerated "extra pages" metric. Temporary files and hugetlb shared memory setup must be cleaned correctly to avoid environmental noise.

## Test/build signals
Build success requires the kernel selftest headers to define the pagemap scan ABI and userfaultfd feature bits. Runtime pass signals are TAP/kselftest results for all planned checks; skip signals include inability to initialize userfaultfd or allocate optional huge-page variants. Failures usually report an ioctl error, unexpected `page_region` length/category, wrong `walk_end`, or lost concurrent dirty update.
