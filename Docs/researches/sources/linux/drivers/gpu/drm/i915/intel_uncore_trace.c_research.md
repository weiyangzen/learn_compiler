# Research: sources/linux/drivers/gpu/drm/i915/intel_uncore_trace.c

## Purpose
Instantiates the uncore MMIO tracepoints declared in `intel_uncore_trace.h`.

## Important APIs/data structures
Defines `CREATE_TRACE_POINTS` before including the trace header when not being parsed by sparse/checker. It does not declare additional runtime data structures.

## Control flow
There is no runtime control flow in this file; inclusion of the trace header with `CREATE_TRACE_POINTS` causes tracepoint definitions to be emitted in this translation unit.

## Dependencies
Depends on Linux tracepoint generation conventions and the local `intel_uncore_trace.h` header.

## Integration points
The generated `trace_i915_reg_rw()` hook is called by uncore read/write implementations to record register accesses when tracing is requested.

## Risks
This file must remain a single tracepoint instantiation site. Multiple `CREATE_TRACE_POINTS` users for the same trace header would create duplicate definitions.

## Test/build signals
Build failures would surface if trace include paths or guards are wrong. Runtime signal is availability of the `i915_reg_rw` trace event.
