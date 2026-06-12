# Research: sources/linux/tools/testing/selftests/mm/folio_split_race_test.c

## Purpose
This test reproduces and guards against a race between shmem THP folio splitting and page-cache lookup. It punches holes with `MADV_REMOVE` while multiple reader threads continuously verify non-punched pages.

## Important APIs/Data Structures
Global sizes are `page_size`, `pmd_pagesize`, `NR_PMD_PAGE`, `TOTAL_PAGES`, `PUNCH_INTERVAL`, `PUNCH_SIZE_FACTOR`, `NUM_READER_THREADS`, and `NUM_ITERATIONS`. `struct shared_ctl` holds atomic stop/failure/verified counters and a pthread barrier. It uses `fill_page()`, `check_page()`, `reader_thread()`, and `run_iteration()`.

## Control Flow
`main()` requires THP and root, saves THP settings, sets shmem THP mode to advise, and runs up to 100 iterations. Each iteration maps shared anonymous memory sized to five PMD pages, enables huge pages, fills every base page with a byte pattern plus page index, confirms shmem THPs, starts 16 readers, then the main thread punches unaligned groups of pages with `MADV_REMOVE`. Readers skip punched ranges and report corruption if non-punched pages change.

## Dependencies
It depends on pthreads, C11 atomics, THP settings helpers, `check_huge_shmem()`, root permissions, shmem THP support, `MADV_REMOVE`, and kselftest helpers.

## Integration Points
Built by the mm Makefile as `folio_split_race_test`, it uses shared mm helpers `vm_util.c` and `thp_settings.c`. It specifically tests correctness around folio split and `filemap_get_entry()` races.

## Risks
The test changes THP settings and relies on cleanup handlers for normal exits/signals. It can be timing-sensitive; 100 iterations and 16 threads increase race exposure but do not prove absence. Lack of shmem THP allocation is treated as a fatal failure inside an iteration.

## Test/Build Signals
Pass prints `All 100 iterations passed`. Failure reports the iteration and corrupted page count, with detailed page/huge-page corruption messages from readers.
