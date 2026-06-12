# Research: sources/linux/drivers/media/platform/st/sti/delta/delta-debug.h

## Purpose
This header declares DELTA debug formatting helpers shared by the V4L2 core and decoder implementations.

## Important APIs/data structures
It exposes `delta_streaminfo_str`, `delta_frameinfo_str`, and `delta_trace_summary`. The functions operate on `struct delta_streaminfo`, `struct delta_frameinfo`, and `struct delta_ctx`.

## Control flow
There is no executable flow. Including files use these declarations to request formatted diagnostics or a context summary.

## Dependencies
The declarations require the DELTA structures to be visible before or through included translation units. The implementation lives in `delta-debug.c`.

## Integration points
This is the narrow API boundary for non-debugfs DELTA diagnostics. It keeps trace formatting out of hot V4L2 and codec code while still allowing consistent log strings.

## Risks
Prototype drift between the header and implementation would break builds. Because the helpers take raw character buffers, callers must provide valid storage and length.

## Test/build signals
The main signal is successful compilation of files that include this header and link against `delta-debug.o`. Runtime signal is consistent debug log formatting across callers.
