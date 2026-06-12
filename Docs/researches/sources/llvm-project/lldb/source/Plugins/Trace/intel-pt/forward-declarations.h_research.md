# Research: sources/llvm-project/lldb/source/Plugins/Trace/intel-pt/forward-declarations.h

## Purpose
This header provides lightweight forward declarations and shared pointer aliases for Intel PT trace classes to reduce include coupling.

## Important APIs/data structures
It forward declares `TraceIntelPT` and `ThreadDecoder`, and defines `TraceIntelPTSP` as `std::shared_ptr<TraceIntelPT>`.

## Control flow
There is no runtime control flow. The header is included where declarations are sufficient, especially by decoder headers that should not require the full `TraceIntelPT` definition.

## Dependencies
It depends only on `<memory>` and the `lldb_private::trace_intel_pt` namespace.

## Integration points
`TraceIntelPTMultiCpuDecoder.h` and related Intel PT components use `TraceIntelPTSP` to express ownership without including the full trace header.

## Risks
Forward declarations can hide ownership or lifetime assumptions. Any code that needs member access must include the full defining header, not this file.

## Test/build signals
Build success is the signal: include cycles should remain reduced and consumers should compile with only declarations where possible.
