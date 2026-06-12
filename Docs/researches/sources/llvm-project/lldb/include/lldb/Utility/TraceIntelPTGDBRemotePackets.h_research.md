# Research: sources/llvm-project/lldb/include/lldb/Utility/TraceIntelPTGDBRemotePackets.h

## Purpose
Extends the generic trace packet schema for Intel Processor Trace-specific remote tracing data and options.

## Important APIs/Data Structures
`IntelPTDataKinds` names Intel PT binary data categories. `TraceIntelPTStartRequest` adds trace size, TSC, PSB, process-buffer, per-CPU, and cgroup filtering options. `JSONUINT64` supports large JSON integers. `LinuxPerfZeroTscConversion` maps TSC values to nanoseconds, and `TraceIntelPTGetStateResponse` adds conversion/filtering state.

## Control Flow
The client builds an Intel PT start request, serializes it, and later parses state responses that include generic trace state plus Intel PT extensions. Time conversion helpers translate between TSC and wall-time units.

## Dependencies
Depends on `TraceGDBRemotePackets.h`, LLVM JSON, chrono, and optional.

## Integration Points
Connects Intel PT trace plug-ins with remote Linux/perf-backed stubs.

## Risks
Header comments explicitly avoid system-dependent types for remote compatibility. JSON large-number encoding, TSC conversion arithmetic, and optional cgroup/per-CPU fields are protocol-sensitive.

## Test/Build Signals
Tests should cover JSON round trips, large integer encodings, per-CPU defaults, TSC conversion formulas, and omitted optional fields.
