# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/linked_funcs.c

## Purpose
Tests linked BPF function behavior, including strong and weak function references, context propagation, and autoload selection.

## Important APIs/Data Structures
Uses `linked_funcs.skel.h`, `bpf_program__set_autoload`, skeleton open/load/attach helpers, and syscall triggering through `SYS_getpgid`. Results are reported through BSS fields such as `output_val*`, `output_ctx*`, and `output_weak*`.

## Control Flow
The test opens the skeleton, configures which programs autoload, loads and attaches it, triggers the relevant syscall path, then compares BSS outputs for two linked-function scenarios.

## Dependencies
Depends on generated BPF code with linked function references, syscall trace attachment support, and expected weak-symbol behavior.

## Integration Points
Integrates BPF linker/subprogram behavior with runtime tracing through the selftest skeleton interface.

## Risks
Weak function resolution can change if BPF object linkage semantics change. Syscall numbers and trace context expectations must match the running architecture.

## Test/Build Signals
Passing requires skeleton open/load/attach success and exact BSS comparisons: computed output values, `SYS_getpgid` context IDs, weak result `42` for the resolved case, and weak result `0` for the unresolved case.
