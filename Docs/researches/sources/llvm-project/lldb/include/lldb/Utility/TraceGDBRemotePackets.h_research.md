# Research: sources/llvm-project/lldb/include/lldb/Utility/TraceGDBRemotePackets.h

## Purpose
Defines JSON packet structures for LLDB's generic gdb-remote tracing protocol, including trace discovery, start/stop, state, and binary data requests.

## Important APIs/Data Structures
Key structs are `TraceSupportedResponse`, `TraceStartRequest`, `TraceStopRequest`, `TraceGetStateRequest`, `TraceBinaryData`, `TraceThreadState`, `TraceCpuState`, `TraceGetStateResponse`, and `TraceGetBinaryDataRequest`. Each packet has `fromJSON` and `toJSON` declarations.

## Control Flow
Remote clients serialize request structs to JSON, send gdb-remote packets, parse responses with `fromJSON`, and inspect optional thread/process/core fields. `IsProcessTracing` distinguishes process-wide requests from thread-specific requests.

## Dependencies
Depends on LLVM JSON, chrono, `lldb-defines.h`, and `lldb-enumerations.h`.

## Integration Points
This is the stable schema layer between trace plug-ins, remote stubs, and packet handling.

## Risks
Schema drift between client and server will break tracing. Optional `tids`, `cpus`, and warnings need careful interpretation. Binary data `kind` strings are protocol contracts.

## Test/Build Signals
Tests should validate JSON round trips, omitted optional fields, process-vs-thread semantics, and unknown/malformed packet rejection.
