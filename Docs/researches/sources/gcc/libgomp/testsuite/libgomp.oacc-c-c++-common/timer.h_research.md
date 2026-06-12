# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/timer.h

## Purpose
Supplies a small CUDA event-based timing utility for tests that need GPU-side elapsed-time measurements without depending on a larger infrastructure layer.

## Important APIs/Data Structures
Global state includes `_Tnum_timers`, arrays of `CUevent` handles for start and stop events, and a `CUstream`. Exposed functions are `init_timers`, `fini_timers`, `start_timer`, and `stop_timer`, all implemented over the CUDA driver API (`cuStreamCreate`, `cuEventCreate`, `cuEventRecord`, `cuEventSynchronize`, `cuEventElapsedTime`).

## Control Flow
`init_timers` allocates event arrays, creates the stream, and creates paired events for each timer slot. `start_timer` records a start event, `stop_timer` records and synchronizes the stop event before computing elapsed milliseconds, and `fini_timers` destroys all events and the stream and frees the arrays.

## Dependencies
Depends on `<cuda.h>` and the CUDA driver library, plus standard allocation and `fprintf/abort` error handling. It assumes callers link against CUDA and that the driver API is initialized elsewhere if required by the environment.

## Integration Points
Intended to be included by tests rather than compiled alone. The global timer arrays make setup cheap for repeated measurements within one process, but they also mean only one shared timer pool exists per translation unit.

## Risks
The header defines non-static functions and mutable globals, so including it in multiple translation units would violate the one-definition rule in C-like builds. Error handling is fatal, which is acceptable for tests but unsuitable for reusable library code.

## Test/Build Signals
There are no `dg-*` directives in the header itself. Build success requires CUDA headers and driver symbols; run-time success is enforced by aborting on any non-`CUDA_SUCCESS` return.
