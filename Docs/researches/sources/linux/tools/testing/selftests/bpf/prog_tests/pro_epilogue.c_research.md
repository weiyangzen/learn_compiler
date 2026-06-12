# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/pro_epilogue.c

## Purpose
This harness validates prologue/epilogue patching cases, including normal epilogue tests, goto-start behavior, explicit exit behavior, kfunc interaction, and a tail-call-specific struct_ops scenario.

## Important APIs/data structures
- `struct st_ops_args` supplies a single `__u64 a` field as test-run context.
- `test_tailcall()` loads `epilogue_tailcall`, attaches a struct_ops map, runs `syscall_epilogue_tailcall`, and checks context/retval results.
- `test_pro_epilogue()` delegates to `RUN_TESTS()` for four skeletons and starts the `tailcall` subtest.

## Control flow
The generic entry point first runs skeleton-declared tests for `pro_epilogue`, `pro_epilogue_goto_start`, `epilogue_exit`, and `pro_epilogue_with_kfunc`. The tailcall subtest loads the tailcall skeleton, attaches its struct_ops map, runs the syscall test program with a zeroed context, and asserts `args.a == 10001` and retval equals twice that value. These values prove only the epilogue of the tail-called subprogram ran.

## Dependencies
Requires generated skeletons, struct_ops map attach support, and `BPF_PROG_TEST_RUN` with context input for the syscall program.

## Integration points
Most behavior is delegated to BPF-side skeletons through `RUN_TESTS`. The local tailcall harness verifies cross-program epilogue behavior through context mutation and retval.

## Risks
The expected numeric values encode a precise BPF-side contract and can become stale if the BPF programs change. Struct_ops attachment availability and kernel support are prerequisites.

## Test/build signals
Pass requires all `RUN_TESTS` groups to pass, struct_ops attach success in the tailcall subtest, successful test run, `args.a == 10001`, and `topts.retval == 20002`.
