# Research: sources/linux/drivers/gpu/trace/Kconfig

## Purpose

This Kconfig file defines the `TRACE_GPU_MEM` option for GPU memory usage tracepoints.

## Important APIs/Data Structures

- `config TRACE_GPU_MEM` is a boolean option named "Enable GPU memory usage tracepoints".
- The help text describes global and per-process GPU memory tracking for profiling and Android requirements.
- The default is `n`.

## Control Flow

- Kernel configuration enables or disables compilation of GPU memory tracepoint support.
- When disabled, the trace object in the matching Makefile is not built.

## Dependencies

- No explicit Kconfig dependencies are declared here.
- The build integration is in `drivers/gpu/trace/Makefile`.
- Tracepoint definitions are provided through `<trace/events/gpu_mem.h>` in the C source.

## Integration Points

- GPU drivers can emit GPU memory trace events when this option is enabled.
- Android or profiling configurations may select this option to expose memory accounting tracepoints.

## Risks

- With no dependencies, incompatible configurations would be caught only at build time.
- Drivers expecting tracepoint symbols must handle configurations where the option is off.

## Test/Build Signals

- Enabling `CONFIG_TRACE_GPU_MEM` should build `trace_gpu_mem.o`.
- Tracepoint symbol availability is the key link-time signal for drivers using `gpu_mem_total`.
