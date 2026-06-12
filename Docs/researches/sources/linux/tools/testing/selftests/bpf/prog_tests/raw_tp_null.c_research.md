# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/raw_tp_null.c

## Purpose
This test validates raw tracepoint programs that receive nullable context values, and also runs expected-failure verifier cases for invalid nullable-context handling.

## Important APIs/data structures
- `test_raw_tp_null()` is the entry point.
- Uses `RUN_TESTS(raw_tp_null_fail)` for negative cases.
- Loads `raw_tp_null.skel.h`, sets `skel->bss->tid`, attaches the skeleton, triggers `trigger_module_test_read(2)`, and checks `skel->bss->i`.

## Control flow
The test first executes the failure skeleton group. It then loads the success skeleton, stores the current TID, attaches the raw tracepoint programs, triggers two module test reads, and expects the BPF-side invocation counter to reach three.

## Dependencies
Requires generated success/failure skeletons, BPF test module support for `trigger_module_test_read`, and raw tracepoint attach support.

## Integration points
The BPF side filters by TID and updates BSS counter `i`. The harness relies on the test module trigger to exercise the raw tracepoint paths.

## Risks
If the BPF test module is unavailable or not configured, the trigger path can fail. The expected invocation count is coupled to the BPF-side program set and trigger semantics.

## Test/build signals
Pass requires negative `RUN_TESTS` results to match expectations, success skeleton load/attach, successful module trigger, and `i == 3`.
