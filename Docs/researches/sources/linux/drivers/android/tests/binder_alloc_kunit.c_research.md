# Research: sources/linux/drivers/android/tests/binder_alloc_kunit.c

## Purpose
This KUnit test file stress-tests the Binder allocator’s buffer splitting, freeing, LRU reuse, and page reclamation behavior across many alignment and free-order combinations.

## Important APIs/Data Structures
- Test case modeling: `enum buf_end_align_type` and `struct binder_alloc_test_case_info`.
- Core helpers: `binder_alloc_test_alloc_buf`, `binder_alloc_test_free_buf`, `binder_alloc_test_free_page`, `binder_alloc_test_alloc_free`, `permute_frees`, `gen_buf_sizes`, `gen_buf_offsets`.
- Fixture state: `struct binder_alloc_test` storing a private allocator, test freelist, anon file, and mmap address.
- Suite lifecycle: `binder_alloc_test_init`, `binder_alloc_test_exit`.
- Test cases: `binder_alloc_test_init_freelist`, `binder_alloc_test_mmap`, `binder_alloc_exhaustive_test`.

## Control Flow
The fixture initializer builds an isolated `list_lru`, initializes a Binder allocator with `__binder_alloc_init()`, opens an anonymous file backed by a custom mmap handler, and maps test transaction memory. The exhaustive test generates buffer sizes and end alignments for five buffers, explores both front-page and back-page sharing patterns, and permutes all free orders. For each case it allocates buffers, verifies expected pages are active, frees in the chosen sequence, checks pages land on the allocator LRU, reallocates to confirm LRU reuse, and finally walks the LRU through `binder_alloc_free_page()` to assert pages are actually released.

## Dependencies
- KUnit framework, anon inode/file helpers, VM mapping helpers, seq_buf utilities.
- Binder allocator headers and internal declarations from the parent Android driver directory.
- `EXPORTED_FOR_KUNIT_TESTING` namespace for test-visible symbols.

## Integration Points
- Directly exercises allocator internals exported conditionally from `binder_alloc.c` and declared in `binder_alloc.h`.
- Uses a private freelist instead of the global Binder shrinker freelist so tests are isolated from system-wide allocator state.
- Registered through the local tests `Makefile`.

## Risks
- The exhaustive combinatorial test count is large (`TOTAL_EXHAUSTIVE_CASES`), so runtime can be significant; the suite marks the exhaustive case as slow.
- Because tests depend on low-level page/LRU behavior, allocator implementation changes can invalidate assumptions even if higher-level Binder functionality still works.
- The custom mmap/file harness must mirror Binder allocator expectations closely or the test can fail for fixture reasons instead of allocator bugs.

## Test/Build Signals
- This is the strongest explicit validation signal in the listed Binder sources.
- The suite uses `KUNIT_CASE_SLOW` for the exhaustive path and asserts the freelist is empty during teardown.
- Module metadata and namespace import confirm it is intended as a first-class kernel test target.
