# Research: sources/linux/drivers/gpu/drm/xe/compat-i915-headers/intel_uncore_trace.h

## Purpose
This header stubs the i915 uncore trace macro for Xe display compatibility.

## Important APIs/data structures
- `trace_i915_reg_rw(a...)` is defined as an empty variadic macro.

## Control flow
There is no runtime control flow. Calls to the trace macro compile away.

## Dependencies
The file has no includes or type dependencies.

## Integration points
Shared display code can leave i915 register trace calls in place while building under Xe, where tracing is either not implemented here or handled by Xe-specific MMIO paths.

## Risks
Register read/write trace visibility is lost for call sites using this macro. Debugging code that expects i915 tracepoints will not see events through this compatibility stub.

## Test/build signals
Build success for code containing `trace_i915_reg_rw()` is the direct signal. Runtime signal is absence of trace output from these specific stubbed calls.
