# Research: sources/linux/tools/testing/selftests/bpf/progs/tracing_failure.c

## Purpose
This file provides negative tracing attachment cases. It attempts to attach fentry/fexit programs to kernel functions that should be denied or unsupported for tracing.

## Important APIs and Data Structures
The program sections target `bpf_spin_lock`, `bpf_spin_unlock`, `__rcu_read_lock`, and `do_exit`. Each entry point is a minimal `BPF_PROG` body. There are no maps or stateful data structures.

## Control Flow
Each program returns zero if it were to run. The meaningful control path is verifier/attach-time rejection before runtime execution.

## Dependencies
It depends on BTF-enabled tracing and `vmlinux.h` function/type names. Optional section names prefixed with `?` indicate selftest-managed optional attachment.

## Integration Points
The userspace tracing failure test loads these programs and asserts that forbidden targets fail with expected errors.

## Risks
Kernel policy changes about traceable functions can invalidate expected failures. Function renames or BTF availability can also affect attach behavior.

## Test/Build Signals
Compilation should succeed. The pass signal is rejection or skipped optional attach for the intended targets, not successful runtime execution.
