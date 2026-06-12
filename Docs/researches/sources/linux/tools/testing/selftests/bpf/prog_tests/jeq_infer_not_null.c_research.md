# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/jeq_infer_not_null.c

## Purpose
Runs verifier-negative tests for nullability inference around `JEQ` comparisons. The wrapper ensures unsafe inferred-not-null states remain rejected by including the generated failing skeleton in the prog_tests binary.

## Important APIs/Data Structures
Uses `jeq_infer_not_null_fail.skel.h` and `RUN_TESTS()`. The skeleton name signals that the BPF-side program is expected to fail verification, and the generated skeleton carries the concrete program sections and expected load outcomes.

## Control Flow
The wrapper delegates directly to the generated verifier-test skeleton through `RUN_TESTS(jeq_infer_not_null_fail)`. There is no local branching, map setup, or attach lifecycle; control immediately enters the common generated-test path where load failure is the expected result.

## Dependencies
Requires skeleton generation from the paired BPF verifier test and selftest harness support. It also depends on the verifier preserving the intended nullability rule for equality comparisons so unsafe inferred-not-null states are not accepted.

## Integration Points
Adds the nullability inference failure cases to the BPF prog_tests runner. This lets a small verifier regression share the same build, execution, and reporting path as larger hand-written runtime tests.

## Risks
All substantive logic lives in the BPF source; this C file only provides the test entry point. If verifier diagnostics or generated expectation formats change, updates are likely needed in the BPF test metadata rather than this wrapper.

## Test/Build Signals
Passing signal is the `RUN_TESTS` harness observing the expected verifier failures. A failing run indicates unexpected verifier acceptance, missing generated skeleton support, or mismatched failure metadata.
