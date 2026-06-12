# Research: sources/linux/samples/trace_events/Makefile

## Purpose
Build sample trace event modules and ensure local trace headers are discoverable.

## Important APIs/Data Structures
Sets `CFLAGS_trace-events-sample.o := -I$(src)` and `CFLAGS_trace_custom_sched.o := -I$(src)`, then maps `CONFIG_SAMPLE_TRACE_EVENTS` and `CONFIG_SAMPLE_TRACE_CUSTOM_EVENTS` to module objects.

## Control Flow
Kbuild compiles selected modules with the sample directory in the include path so `define_trace.h` and `define_custom_trace.h` can find local headers.

## Dependencies
Depends on kernel tracing infrastructure and matching Kconfig symbols.

## Integration Points
Connects trace sample C files and headers to module builds.

## Risks
Without the include flags, trace header regeneration would fail.

## Test/Build Signals
Successful build creates `trace-events-sample.o` and/or `trace_custom_sched.o`.
