# Research: sources/linux/tools/testing/selftests/bpf/progs/tracing_struct_many_args.c

## Purpose
This file extends struct argument tracing coverage to functions with many arguments. It verifies that BPF tracing can decode later arguments, aggregate struct fields, and fexit return values when register and stack argument passing are both involved.

## Important APIs and Data Structures
Globals `t7_*`, `t8_*`, and `t9_*` store observed argument fields and return values. The entry points use `BPF_PROG2` against `bpf_testmod_test_struct_arg_7`, `_8`, and `_9`.

## Control Flow
For each target function, an fentry program records incoming scalar and struct fields. A matching fexit program records the target return value. The program bodies are straight-line assignments.

## Dependencies
The test depends on `vmlinux.h` BTF for bpf_testmod function signatures and struct definitions. It also relies on architecture-specific calling convention support in BPF trampoline argument extraction.

## Integration Points
The userspace selftest calls bpf_testmod functions with known values and reads the globals. The BPF object integrates with fentry/fexit trampoline attachment.

## Risks
Subtle ABI changes can change which arguments are passed in registers versus stack slots. That makes this file a regression detector for tracing argument marshaling.

## Test/Build Signals
Expected signals are successful attachment and exact global matches for all recorded arguments and returns.
