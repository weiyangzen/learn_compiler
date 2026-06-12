# Research: sources/linux/tools/testing/selftests/bpf/test_kmods/bpf_testmod-events.h

## Purpose
This tracepoint header defines the trace events and bare trace hooks exported by `bpf_testmod`. They provide stable attachment targets for BPF raw tracepoint, tracepoint, fentry, and writable tracepoint selftests.

## Important APIs/Data Structures
`TRACE_SYSTEM` is set to `bpf_testmod`. `TRACE_EVENT(bpf_testmod_test_read, ...)` records task, buffer, offset, and length from `struct bpf_testmod_test_read_ctx`. Several `DECLARE_TRACE` entries expose bare tracepoints for write, nullable, raw null, writable, and fentry scenarios. `BPF_TESTMOD_DECLARE_TRACE` adapts to whether `DECLARE_TRACE_WRITABLE` exists.

## Control Flow
There is no standalone execution. Inclusion with `CREATE_TRACE_POINTS` in `bpf_testmod.c` emits tracepoint definitions. Other inclusions see declarations. At the bottom, `TRACE_INCLUDE_PATH`, `TRACE_INCLUDE_FILE`, and `<trace/define_trace.h>` complete trace generation.

## Dependencies
It depends on Linux tracepoint infrastructure and `bpf_testmod.h` context structures. Writable tracepoint support is conditional on kernel macro availability.

## Integration Points
`bpf_testmod.c` calls the generated `trace_*` functions from sysfs read/write paths and fentry test functions. BPF selftests attach programs to these tracepoints to validate argument typing and context handling.

## Risks
Tracepoint prototypes are ABI-like for tests; changing argument order or types can break BPF program expectations. Writable tracepoint compatibility must preserve behavior on kernels with and without `DECLARE_TRACE_WRITABLE`.

## Test/Build Signals
Build success confirms trace generation works. Runtime signal comes from BPF programs attaching to these tracepoints and observing expected context values.
