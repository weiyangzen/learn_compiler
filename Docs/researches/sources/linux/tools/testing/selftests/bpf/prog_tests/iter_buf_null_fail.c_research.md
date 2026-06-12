# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/iter_buf_null_fail.c

## Purpose
Runs verifier-negative iterator tests for null iterator buffer handling. The C driver is intentionally small: its job is to register the generated `iter_buf_null_fail` test object with the common prog_tests harness, while the BPF-side source and generated skeleton define the concrete invalid iterator-buffer scenario.

## Important APIs/Data Structures
Uses `iter_buf_null_fail.skel.h` and the selftest `RUN_TESTS()` macro. The included skeleton is the important generated data structure because it carries the BPF programs, expected load behavior, and any verifier-log expectations produced from the paired BPF test source.

## Control Flow
The sole test function delegates to `RUN_TESTS(iter_buf_null_fail)`. There are no local subtests, manual map operations, or explicit attach calls; the macro-driven harness opens the generated skeleton, attempts the annotated loads, checks expected outcomes, and handles cleanup.

## Dependencies
Requires the generated skeleton and the selftest framework's `RUN_TESTS` convention for verifier tests. Kernel-side iterator verifier support must be present so the invalid null-buffer case reaches the intended verifier rule instead of failing earlier because iterator support is unavailable.

## Integration Points
Integrates BPF iterator null-buffer verifier coverage into the C test runner. It follows the generated-test pattern used by compact verifier regression wrappers, keeping semantic detail in the BPF object while exposing a stable C entry point.

## Risks
Behavior is almost entirely defined in the paired BPF source and skeleton generation; this wrapper gives no additional filtering or setup. If skeleton generation or verifier diagnostics change, this file may still compile while the expected failure metadata needs adjustment.

## Test/Build Signals
Passing signal is the `RUN_TESTS` harness completing the skeleton's expected verifier checks. A failure usually indicates verifier behavior drift for iterator null buffers, missing iterator feature support, or stale generated-test expectations.
