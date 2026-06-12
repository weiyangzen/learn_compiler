# Research: sources/linux/tools/testing/selftests/mm/split_huge_page_test.c

## Purpose
This test validates splitting anonymous THPs, PTE-mapped THPs, tmpfs/file-backed THPs, and pagecache large folios through `/sys/kernel/debug/split_huge_pages`. It verifies data preservation and resulting folio orders.

## Important APIs/data structures
Global sizing state includes `pagesize`, `pageshift`, `pmd_pagesize`, `pmd_order`, and `expected_orders`. Important helpers are `write_debugfs()`, `is_backed_by_folio()`, `gather_after_split_folio_orders()`, `check_after_split_folio_orders()`, `split_pmd_zero_pages()`, `split_pmd_thp_to_order()`, `split_pte_mapped_thp()`, `split_file_backed_thp()`, `create_pagecache_thp_and_fd()`, and `split_thp_in_pagecache_to_order_at()`.

## Control flow
`main()` requires root, checks THP availability, opens `/proc/self/pagemap` and `/proc/kpageflags`, computes a dynamic plan, and runs split scenarios across supported orders. Anonymous tests allocate PMD-aligned THPs and write debugfs commands by pid/address range. File tests mount tmpfs with `huge=always`, create file-backed THPs, and split by path or process range. Pagecache tests optionally use a caller-provided filesystem path or a temporary directory, split full folios or offsets, and validate folio-order histograms.

## Dependencies
It depends on debugfs split-huge-page support at `/sys/kernel/debug/split_huge_pages`, root privileges, `vm_util.h`, `thp_settings.h`, `/proc/kpageflags`, `/proc/self/pagemap`, tmpfs, optional XFS or other large-folio-capable filesystems, `/proc/sys/vm/drop_caches`, and mount/unmount support.

## Integration points
`run_vmtests.sh` invokes `./split_huge_page_test ${SPLIT_HUGE_PAGE_TEST_XFS_PATH}` under the `thp` category and can create a loop-mounted XFS filesystem when no path is supplied. The test targets kernel THP split, file THP split, and pagecache folio split code paths.

## Risks
The test is highly environment-sensitive: it needs root, debugfs, THP, kpageflags access, and suitable filesystems. It writes to `drop_caches`, mounts tmpfs, may rely on external XFS setup, and uses debugfs commands with tightly formatted address/order inputs. Folio-order validation through pagemap/kpageflags can fail if page flags are unavailable or if the filesystem does not generate large pagecache folios.

## Test/build signals
Build success requires THP and vm utility helpers plus kselftest headers. Runtime pass messages name each split order and scenario. Skips occur for missing THP or missing large pagecache folios; failures report corrupted data, unexpected folio order histograms, unsplit THPs, debugfs input problems, or filesystem setup errors.
