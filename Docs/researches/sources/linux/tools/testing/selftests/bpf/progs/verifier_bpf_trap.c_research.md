# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_bpf_trap.c

## Purpose
This verifier test covers `__builtin_trap` and `__bpf_trap` handling. It distinguishes unreachable/dead traps from reachable traps that should be rejected.

## Important APIs and Data Structures
Programs include `bpf_builtin_trap_with_simple_c`, `bpf_trap_with_simple_c`, `bpf_trap_at_func_end`, `dead_bpf_trap_in_middle`, and `live_bpf_trap_in_middle`. Expected failure messages mention unexpected `__bpf_trap()` and possible uninitialized variables.

## Control Flow
Some C paths compile traps into code that is unreachable or at a valid terminating location and should verify. Other paths leave a reachable trap in the middle of execution and should fail verification.

## Dependencies
The file depends on compiler lowering of trap builtins, BPF trap support, socket program verification, and `bpf_misc.h`.

## Integration Points
The verifier runner loads each annotated socket section and compares success/failure against the embedded expectations.

## Risks
Compiler optimization level can affect whether trap code is emitted or eliminated. Verifier diagnostics are part of the expected result.

## Test/Build Signals
Expected signals are success for valid/dead trap patterns and rejection for reachable trap patterns.
