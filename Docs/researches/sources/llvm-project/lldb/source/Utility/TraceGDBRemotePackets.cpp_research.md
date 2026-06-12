# Research: sources/llvm-project/lldb/source/Utility/TraceGDBRemotePackets.cpp

## Purpose
Implements JSON serialization and deserialization for generic LLDB trace GDB remote packets. It covers trace support discovery, start/stop requests, state queries, binary data descriptors, thread/cpu trace state, warnings, and binary data requests.

## Important APIs/Data Structures
Packet types include `TraceSupportedResponse`, `TraceStartRequest`, `TraceStopRequest`, `TraceGetStateRequest`, `TraceBinaryData`, `TraceThreadState`, `TraceGetStateResponse`, `TraceCpuState`, and `TraceGetBinaryDataRequest`. Each uses `fromJSON` and/or `toJSON` overloads. `TraceStartRequest::IsProcessTracing`, `TraceStopRequest::IsProcessTracing`, and `TraceGetStateResponse::AddWarning` add behavior.

## Control Flow
Each `fromJSON` creates an `ObjectMapper`, maps required and optional fields, and returns false on malformed input. `toJSON` constructs LLVM JSON objects with protocol field names. CPU IDs are parsed through `uint64_t` and cast to LLDB CPU ID type.

## Dependencies
Depends on `TraceGDBRemotePackets.h`, LLVM JSON `ObjectMapper`, `json::Value`, and LLDB id typedefs.

## Integration Points
`StringExtractorGDBRemote.cpp` recognizes `jLLDBTrace*` packet names that carry these JSON payloads. Trace plugins and remote stubs can share these structures as the wire contract.

## Risks
Process tracing is represented by absence of `tids`, so default/optional handling must be consistent across client and server. `AddWarning` stores `warning.data()`, relying on string conversion semantics. CPU ID casts need range awareness.

## Test/Build Signals
Tests should round-trip all packet types, distinguish process vs thread tracing, verify missing required fields fail, cover warnings insertion, optional CPU IDs, and JSON field-name stability.
