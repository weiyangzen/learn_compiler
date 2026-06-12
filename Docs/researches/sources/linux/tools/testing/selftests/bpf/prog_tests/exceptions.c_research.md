# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/exceptions.c

## Purpose
Tests BPF exception throwing, unwinding, default values, tail calls, assertion helpers, extension interactions, and expected failure cases.

## Important APIs/data structures
Uses `exceptions`, `exceptions_ext`, `exceptions_fail`, and `exceptions_assert` skeletons. Uses `bpf_prog_test_run_opts` with `pkt_v4`, a jump-table map, a large verifier `log_buf`, and macros `RUN_SUCCESS` and `RUN_EXT`.

## Control flow
Failure tests run first. Success tests load the main skeleton, populate the tail-call map, and run many programs with expected return values. Extension subtests open an extension skeleton with kernel logs, set attach targets to exception callbacks or subprograms, assert expected load/attach outcomes, and sometimes rerun main programs after attachment.

## Dependencies
Requires BPF exception support, extension/fentry/fexit attach support, packet fixture availability, and generated skeletons.

## Integration points
Exercises exception semantics across tail calls, global functions, callbacks, and extension programs.

## Risks
Verifier log message matching is sensitive to kernel wording.

## Test/build signals
Success is exact return values for valid programs and expected `-EINVAL`/log substrings for invalid extension cases.
