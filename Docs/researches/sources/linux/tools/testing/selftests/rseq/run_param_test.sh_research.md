# Research: sources/linux/tools/testing/selftests/rseq/run_param_test.sh

## Purpose
Drives the rseq parameterized stress tests across operation types, CPU-scaled thread counts, compare-twice variants, mm_cid variants, and injected interruption modes.

## Important APIs/Data Structures
Important data structures are the `TEST_LIST`, `TEST_NAME`, and `INJECT_LIST` shell arrays plus `REPS`, `SLOW_REPS`, and `NR_THREADS`. It invokes `param_test`, `param_test_compare_twice`, `param_test_mm_cid`, and `param_test_mm_cid_compare_twice`.

## Control Flow
`do_tests()` iterates all operation modes with optional extra flags. The script first runs defaults, then loop injection points 1-9, then blocking yield/kill/sleep injection in legacy mode, probes optimized support with `check_optimized`, and repeats blocking injection in optimized mode when available.

## Dependencies
Depends on bash arrays, `/proc/cpuinfo`, the rseq test binaries in the working directory, and glibc tunable support for disabling automatic rseq registration.

## Integration Points
This is the broad rseq stress wrapper used by kselftest to exercise data-structure operations under abort, signal, yield, kill, and sleep perturbations.

## Risks
Large CPU counts multiply thread count by six and can make the run heavy. The script exits on the first failing subtest, so later modes may remain untested. It uses positional injection expansion that assumes the arrays remain numeric and compact.

## Test/Build Signals
Passing requires every invoked binary to exit zero. Optimized-mode absence is treated as a skip after `check_optimized` reports unsupported.
