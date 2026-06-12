# Research: sources/linux/tools/testing/radix-tree/main.c

## Purpose
`main.c` is the comprehensive userspace radix-tree/XArray/IDR test driver. It combines regression tests, iteration race tests, single-thread radix-tree checks, IDR/IDA tests, tag-copy checks, and benchmarks into one executable.

## Important APIs/Data Structures
- `__gang_check()`, `gang_check()`, and `big_gang_check()` validate gang lookup/full-scan behavior around dense ranges and wraparound-style randomized starts.
- `add_and_check()` and `dynamic_height_check()` validate basic insert/delete and radix-tree height adjustment.
- `copy_tag_check()` and `check_copied_tags()` validate tag copying across random ranges and boundary cases using `tag_tagged_items()` and `verify_tag_consistency()`.
- `single_thread_tests()` sequences multiorder, tag, gang, IDR/IDA, and tag-copy tests with RCU barriers and allocation counters.
- `main()` handles `-l`, `-s`, and `-v` options, seeds randomness, initializes RCU/radix-tree state, and runs all test groups.

## Control Flow
The process starts by parsing options: `-l` enables longer runs, `-s` fixes the random seed, and `-v` increases verbosity. It registers the main thread with RCU, initializes radix-tree support, runs XArray and regression tests, runs two iteration stress tests plus `iteration_test2()`, then runs `single_thread_tests()`. After functional tests, it simulates CPU-dead cleanup for preallocated nodes, runs benchmarks, waits for RCU callbacks, unregisters from RCU, prints completion, and exits zero.

## Dependencies
The file depends on POSIX stdio/stdlib/unistd/time/assert/limits headers, Linux slab and radix-tree compatibility headers, and local `test.h`/`regression.h`. It calls functions implemented in other files from this test directory, including `multiorder_checks()`, `tag_check()`, `idr_checks()`, `ida_tests()`, `iteration_test()`, `iteration_test2()`, `xarray_tests()`, regression tests, and `benchmark()`.

## Integration Points
This is the primary binary built by the local Makefile's `main` target. It integrates nearly every object listed in `OFILES`, making it the best broad signal for userspace radix-tree harness health. The seed printout gives reproducibility for random failures.

## Risks
Many checks rely on pseudo-random ranges; failures should be reproduced with the printed seed. Long mode significantly increases loop counts and duration. `copy_tag_check()` divides by a count-derived value guarded by `count / 10 + 2`, so it avoids zero divisors but still depends on random distribution for coverage. Any helper that leaks items will surface later through allocation counters rather than necessarily at the failing operation.

## Test/Build Signals
Successful execution prints the random seed, `running tests`, and `tests completed`. Assertions, aborts, pthread errors, or nonzero leak counters indicate failures. Higher verbosity provides allocation/preempt counters after major phases and benchmark timings.
