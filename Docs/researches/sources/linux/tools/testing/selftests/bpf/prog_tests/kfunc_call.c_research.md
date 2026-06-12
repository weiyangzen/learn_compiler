# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/kfunc_call.c

## Purpose
Comprehensively tests kfunc call verification and runtime behavior for TC, syscall, null-context, subprogram, light-skeleton, and destructive-kfunc cases.

## Important APIs/Data Structures
Defines `enum kfunc_test_type`, `struct kfunc_test_params`, success/failure test tables, verifier log buffer, skeletons `kfunc_call_test`, `kfunc_call_fail`, light skeletons, subprog skeletons, destructive skeleton, and capability helpers.

## Control Flow
`test_main()` iterates table entries: success cases load normal and light skeletons, locate a program by name, run it, and compare retval; failure cases enable one failing program, load with kernel log capture, optionally run it, and check expected verifier text. Additional subtests run kfuncs from subprograms and test destructive kfunc loading with and without `CAP_SYS_BOOT`.

## Dependencies
Requires kfunc support, packet fixtures for TC cases, syscall program test-run support, light skeletons, verifier log stability, and Linux capabilities.

## Integration Points
Exercises kfunc verifier rules, runtime return paths, libbpf and lskel loading, BPF-to-BPF subprogram calls, and destructive capability gating.

## Risks
Verifier error message substrings are brittle. Capability manipulation must restore state. Test table retval semantics distinguish load-time verifier failures from runtime syscall errors.

## Test/Build Signals
Passing signals are expected retval matches for success cases, expected verifier/runtime failures and log substrings for negative cases, subprog result fields, and destructive load failure after dropping `CAP_SYS_BOOT`.
