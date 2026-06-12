# Research: sources/linux/mm/kfence/kfence_test.c

## Purpose
`kfence_test.c` is the KUnit test suite for KFENCE. It forces guarded allocations, triggers memory safety violations, captures console report lines through the printk console tracepoint, and verifies that allocation, free, reporting, cache, and bulk-operation behavior match KFENCE expectations.

## Important APIs and Data Structures
- Console capture state: `observed` with a spinlock, line count, and two matched lines.
- Report expectation model: `struct expect_report` with error type, function, address, and write/read flag.
- Allocation helpers: `setup_test_cache()`, `test_cache_destroy()`, `test_alloc()`, and `test_free()`.
- Allocation policy enum: `ALLOCATE_ANY`, `ALLOCATE_LEFT`, `ALLOCATE_RIGHT`, and `ALLOCATE_NONE`.
- KUnit suite hooks: `test_init()`, `test_exit()`, `kfence_suite_init()`, `kfence_suite_exit()`, and `kunit_test_suites()`.

## Control Flow
Suite initialization registers `probe_console()` on the console tracepoint. Each test clears observed output, optionally marks itself as needing a private memcache based on the `-memcache` test name suffix, and then allocates from KFENCE by looping until the sampling gate returns a guarded object matching the requested placement policy.

Error tests perform a bad read/write, double free, invalid free, canary corruption, or invalid pool access, then call `report_matches()` to compare the captured header and address line against expected report fragments. Non-error tests verify cache shrinking, bulk free, constructor behavior, `GFP_ZERO`, init-on-free, `SLAB_TYPESAFE_BY_RCU`, `krealloc()`, and bulk allocation interactions. Suite exit unregisters the tracepoint and synchronizes tracepoint teardown.

## Dependencies
The test depends on KUnit, KFENCE internals, slab and kmalloc caches, printk console trace events, jiffies/timeouts, random sizes, tracepoint registration, architecture-specific `arch_kfence_test_address()`, and frame-preserving compiler flags from the Makefile.

## Integration Points
- Validates report text emitted by `report.c`.
- Exercises allocation/free/page-fault behavior in `core.c`.
- Uses slab internals such as `virt_to_slab()`, `obj_to_index()`, `objs_per_slab()`, and kmalloc cache alignment checks.
- The `-memcache` duplicate cases exercise both kmalloc and custom `kmem_cache` paths.

## Risks
- Tests depend on console output format and stack trace symbol visibility; report wording or compiler optimization changes can break matching.
- `test_alloc()` loops up to `100 * kfence_sample_interval`, so large intervals or scheduling delays can make tests slow or flaky.
- Console capture stores only two lines; extra interleaved reports can overwrite expected state.
- Some tests are conditional on config or runtime behavior, such as init-on-free and sample interval limits.

## Test/Build Signals
- Build with `CONFIG_KFENCE_KUNIT_TEST`; `kfence_test.o` should use no sibling-call optimization and frame pointers.
- Passing cases cover out-of-bounds read/write, use-after-free, nofault behavior, invalid/double free, corruption, aligned OOB gaps, cache shrink, bulk free/alloc, init-on-free, constructors, `GFP_ZERO`, invalid access, RCU-safe caches, and `krealloc()`.
- Failures usually indicate report-format drift, allocation sampling not opening, or core KFENCE metadata/protection regressions.
