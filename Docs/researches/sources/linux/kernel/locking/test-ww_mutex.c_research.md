# Research: sources/linux/kernel/locking/test-ww_mutex.c

## Purpose
This file is a loadable self-test module for Linux wound/wait mutexes. It exercises both wound-wait and wait-die classes, basic mutual exclusion, recursive acquisition detection, ABBA deadlock detection and recovery, larger cyclic locking patterns, and randomized stress workloads.

## Important APIs/Data Structures
Key APIs are `ww_mutex_init()`, `ww_mutex_lock()`, `ww_mutex_trylock()`, `ww_mutex_lock_slow()`, `ww_mutex_unlock()`, `ww_acquire_init()`, and `ww_acquire_fini()`. The main local structures are `test_mutex`, `test_abba`, `test_cycle`, `stress`, and `reorder_lock`. Global test classes are `wd_class` and `ww_class`, and the module uses an unbound workqueue plus completions to create controlled contention.

## Control Flow
`test_ww_mutex_init()` seeds the PRNG, creates the workqueue and sysfs group, then runs all tests once. `run_tests_store()` allows reruns through the `run_tests` sysfs attribute under a mutex. `run_test_classes()` invokes `run_tests()` for wound and die classes. `run_tests()` sequences simple exclusion, self-locking checks, ABBA scenarios with and without recovery, CPU-scaled cycles, and stress modes. Worker functions coordinate through completions and return failures via stored result fields or kernel log errors.

## Dependencies
The file depends on workqueues, completions, kthreads/scheduling helpers, slab allocation, random state helpers, sysfs/kobjects, and the public ww mutex API. `CONFIG_DEBUG_WW_MUTEX_SLOWPATH` changes acquisition initialization to disable synthetic deadlock injection for selected tests.

## Integration Points
It registers as a kernel module with `module_init()` and `module_exit()`, exposes `/sys/kernel/test_ww_mutex/run_tests`, and validates behavior expected from `kernel/locking/ww_mutex.h` and the normal or RT ww mutex implementation selected by the build.

## Risks
Stress tests are time-based and CPU-count-sensitive, so slow or heavily loaded systems may expose timing flakiness. The tests deliberately create deadlocks and rely on correct slowpath recovery; bugs can leave workqueue items delayed or mutex state inconsistent. The global PRNG is protected by `rng_lock`, but test reproducibility is limited because it is seeded from `get_random_u64()`.

## Test/Build Signals
Successful initialization logs that all ww mutex selftests passed. Failures return negative errno from module init and print specific messages such as mutual exclusion failure, missed ABBA deadlock, or cyclic deadlock not resolved. The file is itself a test signal for `CONFIG_WW_MUTEX_SELFTEST`-style builds when included by the locking test configuration.
