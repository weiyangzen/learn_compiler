# Research: sources/llvm-project/lldb/unittests/Utility/TraceGDBRemotePacketsTest.cpp

## Purpose
Tests serialization, deserialization, and timestamp conversion for Intel PT GDB remote trace state packets.

## Important APIs/Data Structures
TraceIntelPTGetStateResponse, TraceIntelPTThreadTrace, LinuxPerfZeroTscConversion, fromJSON, toJSON, ToNanos, llvm::Expected.

## Control Flow
The first test builds a response with trace buffers and TSC conversion data, round-trips it through JSON, and compares JSON plus pre/post nanosecond conversion. The second test covers an empty response with no conversion payload.

## Dependencies
Depends on lldb/Utility/TraceIntelPTGDBRemotePackets.h, LLVM JSON support through toJSON/fromJSON, gtest, and limits.

## Integration Points
These packet structures are part of LLDB's gdb-remote trace protocol, bridging lldb-server trace data to client-side trace consumers.

## Risks
Timestamp conversion uses very large values near signed boundaries, so integer overflow and precision changes are important. JSON field compatibility matters for remote protocol stability.

## Test/Build Signals
Gtest round-trip assertions and exact nanosecond constants protect packet schema and conversion math.
