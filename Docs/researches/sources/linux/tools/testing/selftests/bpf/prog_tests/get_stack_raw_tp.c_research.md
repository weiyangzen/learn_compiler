# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/get_stack_raw_tp.c

## Purpose
Verifies stack capture from a raw tracepoint program, including kernel stack, user stack, and user build-id stack reporting through a perf buffer.

## Important APIs/Data Structures
Defines `struct get_stack_trace_t`, perf-buffer callback `get_stack_print_output()`, BPF object files `test_get_stack_rawtp.bpf.o` and error variant, raw tracepoint attach to `sys_enter`, `perf_buffer__new()`, `load_kallsyms()`, and CPU affinity.

## Control Flow
The test first confirms the error object fails to load, then loads the valid raw tracepoint object, finds program and perf map, loads kallsyms, pins the current thread to CPU 0, attaches the raw tracepoint, creates a perf buffer, triggers syscalls with `nanosleep()`, and polls until expected samples arrive.

## Dependencies
Requires raw tracepoint support, perf buffers, kallsyms, pthread affinity APIs, and stack helper support.

## Integration Points
Connects BPF raw tracepoint execution to perf-buffer sample delivery and userspace stack validation.

## Risks
Kernel stack validation differs depending on JIT state: non-JIT expects `___bpf_prog_run`, while JIT only requires a non-empty stack. CPU affinity failure aborts the run.

## Test/Build Signals
Passing signals are rejection of the bad object, successful valid load/attach, perf-buffer samples without corrupted stack reports, and polling until the expected sample count is consumed.
