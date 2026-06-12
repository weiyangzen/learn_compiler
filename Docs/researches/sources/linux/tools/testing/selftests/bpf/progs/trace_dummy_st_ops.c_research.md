# Research: sources/linux/tools/testing/selftests/bpf/progs/trace_dummy_st_ops.c

## Purpose
This tracing program validates fentry tracing of a dummy struct-ops callback context. It reads a value from the struct-ops context and stores it in a global.

## Important APIs and Data Structures
The global `val` is the observable output. The entry point `fentry_test_1` receives `__u64 *st_ops_ctx`. It uses `bpf_probe_read_kernel` to read one integer-sized value from kernel memory.

## Control Flow
When `test_1` is entered, the program reads from `st_ops_ctx` into `val` and returns zero. There is no branching beyond helper success/failure behavior.

## Dependencies
The program depends on fentry attachment and a valid BPF struct-ops test context. Headers provide BPF helper prototypes and tracing macros.

## Integration Points
It integrates with struct-ops selftests that invoke a dummy operation and then inspect `val` through the skeleton.

## Risks
The test assumes the context pointer points to readable kernel memory with the expected layout. Context ABI changes can break the read or make the stored value meaningless.

## Test/Build Signals
The key signal is successful fentry attach and an updated `val` after the struct-ops path runs.
