# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/string_kfuncs.c

## Purpose
This file validates BPF string kfunc behavior. It runs success and failure skeleton suites and separately checks that overly long string inputs return `-E2BIG` for many string operations.

## Important APIs/data structures
The file lists string operation test cases such as `strcmp`, `strcasecmp`, `strlen`, `strstr`, and bounded variants. It uses `string_kfuncs_success`, `string_kfuncs_failure1`, and `string_kfuncs_failure2` skeletons, `bpf_object__find_program_by_name`, and `bpf_prog_test_run_opts`.

## Control flow
`test_string_kfuncs()` runs generated success tests and first failure tests, then calls `run_too_long_tests()`. That helper loads the second failure skeleton, fills `long_str` with `a`, constructs each `test_<name>_too_long` program name, runs it as a subtest, and asserts `topts.retval == -E2BIG`.

## Dependencies
Dependencies include generated skeletons for the BPF string-kfunc test objects and kernel support for the tested string kfunc set.

## Integration points
The harness maps user-space subtest names to BPF program names generated in the companion object. It uses BSS string content as the input for too-long checks.

## Risks
Program name drift in the BPF object will break lookup. New kernel limits or changed errno conventions for long string reads would require expected-value updates.

## Test/build signals
Passing signals are successful `RUN_TESTS` for success/failure skeletons, successful load of `string_kfuncs_failure2`, successful test-run for each too-long program, and `-E2BIG` return values.
