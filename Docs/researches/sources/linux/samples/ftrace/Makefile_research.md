# Research: sources/linux/samples/ftrace/Makefile

## Purpose

Kbuild makefile for the ftrace sample modules.

## Important APIs and Data Structures

Important declarations are objects controlled by `CONFIG_SAMPLE_FTRACE_DIRECT`, `CONFIG_SAMPLE_FTRACE_DIRECT_MULTI`, `CONFIG_SAMPLE_FTRACE_OPS`, and `CONFIG_SAMPLE_TRACE_ARRAY`; `CFLAGS_sample-trace-array.o := -I$(src)`.

## Control Flow

Selects direct, multi-direct, ops benchmark, and trace-array samples and ensures the trace-array source can include its local generated trace header. Kbuild evaluates the conditional variables during the samples build and emits either kernel objects or userspace binaries.

## Dependencies

Depends on the surrounding Linux kbuild samples infrastructure, relevant Kconfig symbols or user program build support, exported UAPI headers where included, and the toolchain variables supplied by the top-level build.

## Integration Points

Integrates the sample directory with `make samples`, module builds, or userspace sample builds so the adjacent source files are compiled in the intended configuration.

## Risks

Changing object names, config guards, or include flags can silently drop a sample from the build or make it use stale system headers instead of exported kernel headers.

## Test and Build Signals

Build signal is the expected object or binary appearing when the corresponding config/build path is enabled, with no unexpected rebuild warnings or missing-header failures.
