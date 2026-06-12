# Research: sources/linux/drivers/gpu/trace/Makefile

## Purpose

This Makefile connects the GPU memory tracepoint object to the `TRACE_GPU_MEM` Kconfig option.

## Important APIs/Data Structures

- `obj-$(CONFIG_TRACE_GPU_MEM) += trace_gpu_mem.o` is the single build rule.

## Control Flow

- Kbuild includes `trace_gpu_mem.o` only when `CONFIG_TRACE_GPU_MEM` is enabled.

## Dependencies

- `CONFIG_TRACE_GPU_MEM` is defined in the adjacent Kconfig.
- `trace_gpu_mem.c` provides the tracepoint implementation/export.

## Integration Points

- GPU driver builds that depend on GPU memory tracepoints rely on this object being present under the selected config.

## Risks

- The Makefile is intentionally minimal; any future trace objects must be added explicitly.
- Mismatched Kconfig and source names would cause missing object or symbol issues.

## Test/Build Signals

- With `CONFIG_TRACE_GPU_MEM=y`, the object should compile and link into the kernel.
- With the option disabled, no GPU memory tracepoint object should be built from this directory.
