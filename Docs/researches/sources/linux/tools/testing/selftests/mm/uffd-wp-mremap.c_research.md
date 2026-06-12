# Research: sources/linux/tools/testing/selftests/mm/uffd-wp-mremap.c

## Purpose
`uffd-wp-mremap.c` verifies that userfaultfd write-protect pagemap bits are cleared after `mremap()` when remap events were not requested. It covers base pages, THP sizes, hugetlb sizes, private/shared mappings, and swapped-out non-hugetlb ranges.

## Important APIs/Data Structures
- Uses global page-size arrays for base page, THP, and hugetlb folio sizes.
- `struct testcase` combines size list, private/shared mode, swapout mode, and hugetlb flag.
- Uses `thp_settings` helpers, `detect_hugetlb_page_sizes()`, `pagemap_is_populated()`, `pagemap_is_swapped()`, `pagemap_get_entry()`, and `PM_UFFD_WP`.
- Uses `userfaultfd_open()`, `uffd_register()`, `UFFDIO_WRITEPROTECT`, `mremap()`, and aligned `mmap()` helpers.

## Control Flow
- `main()` discovers page sizes, saves and disables THP settings, sets the kselftest plan, opens pagemap, then runs each testcase size combination.
- `test_one_folio()` allocates and populates a folio, opens userfaultfd, registers WP mode, applies write protection, optionally pages out the folio, checks all PTEs have `PM_UFFD_WP`, remaps to a new aligned address, then checks all PTEs no longer have `PM_UFFD_WP`.
- THP allocation temporarily enables the selected THP order and restores previous settings after allocation.

## Dependencies
- Depends on `uffd-common.h`, `vm_util.h`, `thp_settings.h`, userfaultfd kernel features, pagemap, THP sysfs, and hugetlb availability.
- Swapout cases depend on functional `MADV_PAGEOUT` and enabled swap.

## Integration Points
- Reuses common userfaultfd open/register helpers but manages its own mapping lifecycle.
- Uses kselftest plan and per-case pass/fail/skip reporting.
- Integrates with THP setting stack helpers to avoid permanently altering system THP configuration.

## Risks
- THP and hugetlb allocation can fail because of kernel configuration, memory fragmentation, or pool size.
- Swapout cases can skip when pages cannot be forced into swap.
- The test assumes power-of-two folio sizes and aligned remap destinations.
- Failure to restore THP settings would affect subsequent mm selftests, though the file attempts restore at the end.

## Test/Build Signals
- Prints detected THP and hugetlb sizes and `[RUN]` lines for each folio combination.
- Uses kselftest pass, fail, and skip result lines per planned case.
- Exits fail if any result failed; otherwise exits pass.
