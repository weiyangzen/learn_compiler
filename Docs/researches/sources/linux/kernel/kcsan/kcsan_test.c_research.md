# Research: sources/linux/kernel/kcsan/kcsan_test.c

## Purpose
`kcsan/kcsan_test.c` is the KUnit test suite for KCSAN runtime behavior. It creates controlled races, captures KCSAN console reports, and verifies expected report presence, absence, access types, and barrier semantics.

## Important APIs/Data Structures
- `access_kernels[2]` holds the two current test access functions executed by worker threads.
- `observed` stores selected console report lines captured by the `console` tracepoint.
- `struct expect_report` describes expected top-frame functions, access addresses, sizes, and access types.
- Test kernels perform plain reads/writes, atomics, data-racy accesses, assertions, scoped assertions, seqlock patterns, jiffies reads, struct/array accesses, and memory-ordering examples.
- `nthreads_gen_params()` parameterizes threaded tests from 2 to 32 threads, adjusted for CPU availability and preemption model.
- `test_init()`/`test_exit()` create and stop torture kthreads for concurrent access generation.

## Control Flow
Suite initialization registers a console tracepoint probe. Each threaded test starts worker threads through torture infrastructure, sets `access_kernels[]`, and loops until a matching report appears or a time window expires. The console probe captures the KCSAN title and two access lines for matching. Tests compare captured text against `expect_report`, allowing either access order and optional reordered suffixes under weak-memory mode.

The suite includes a no-thread barrier test that directly inspects `current->kcsan_ctx.reorder_access`, plus many race/no-race tests covering value-change filtering, unknown origin, atomics, data_race annotations, `__data_racy`, exclusive assertions, scoped assertions, ignored jiffies/seqlock patterns, permissive one-bit changes, and correct/missing barriers.

## Dependencies
- KUnit, torture kthread control, timers, printk console tracepoint, tracepoint synchronization, and scheduler timing.
- Public KCSAN check/assertion APIs and runtime enable/disable helpers.
- Kernel synchronization primitives including seqlocks, spinlocks, mutexes, atomics, and memory barriers.
- `CONFIG_KCSAN_WEAK_MEMORY`, `CONFIG_KCSAN_REPORT_ONCE_IN_MS`, `CONFIG_KCSAN_INTERRUPT_WATCHER`, and compiler support for compound read-before-write affect expectations.

## Integration Points
- Registered through `kunit_test_suites(&kcsan_test_suite)`.
- Tests the externally visible behavior of `core.c` and `report.c` by matching real KCSAN log output rather than private state alone.
- Uses the torture framework to generate concurrent task and timer interrupt accesses.

## Risks
- Console-output matching is intentionally close to user-visible reports; formatting changes in `report.c` can break tests.
- Timing-dependent races can be flaky on very small CPU counts or unusual preemption configurations; the parameter generator limits thread counts accordingly.
- Tests disable KCSAN in helper sections with `__no_kcsan` and runtime disable calls; missing annotations would contaminate results.
- Weak-memory mode permits reordered report variants, requiring broader matching.

## Test/Build Signals
- Built when `CONFIG_KCSAN_KUNIT_TEST` is enabled.
- KUnit suite name is `kcsan`; each test is parameterized by thread count except `test_barrier_nothreads`.
- Suite init/exit register and unregister the console tracepoint.
- Passing tests indicate report formatting, race detection, atomic filtering, scoped assertions, and barrier instrumentation match KCSAN expectations.
