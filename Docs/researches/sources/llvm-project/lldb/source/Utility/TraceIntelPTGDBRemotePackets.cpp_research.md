# Research: sources/llvm-project/lldb/source/Utility/TraceIntelPTGDBRemotePackets.cpp

## Purpose
Adds Intel PT-specific JSON packet support on top of the generic trace packet schema. It also implements Linux perf zero-time/TSC conversion helpers used by Intel PT trace state.

## Important APIs/Data Structures
Defines `IntelPTDataKinds` string constants, `TraceIntelPTStartRequest`, `JSONUINT64`, `LinuxPerfZeroTscConversion`, and `TraceIntelPTGetStateResponse` conversions. Important methods include `TraceIntelPTStartRequest::IsPerCpuTracing`, `LinuxPerfZeroTscConversion::ToNanos`, and `ToTSC`.

## Control Flow
`JSONUINT64` accepts either JSON numbers or string numbers with automatic radix. Intel PT start parsing first parses generic `TraceStartRequest`, then maps Intel PT fields. Extra process-level fields are required only when process tracing is requested. Serialization extends the base generic trace JSON object.

## Dependencies
Depends on `TraceIntelPTGDBRemotePackets.h`, generic trace packet JSON helpers, LLVM JSON, and LLVM formatting.

## Integration Points
Intel PT trace plugins and remote servers use these packet types for `jLLDBTraceStart` and `jLLDBTraceGetState` payloads. Data kind constants identify binary blobs such as `iptTrace` and perf context-switch traces.

## Risks
`JSONUINT64` string parsing reports two path errors on invalid strings. `ToNanos` and `ToTSC` assume nonzero `time_mult` and valid shift values. Process-only fields are conditionally required, so compatibility depends on both sides using the same tracing mode semantics.

## Test/Build Signals
Tests should round-trip numeric and string `JSONUINT64`, process/thread/per-cpu start requests, missing conditional fields, TSC conversion inverses for representative values, and Intel PT get-state extension fields.
