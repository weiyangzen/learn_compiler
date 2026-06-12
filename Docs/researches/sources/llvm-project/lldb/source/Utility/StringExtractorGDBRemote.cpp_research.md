# Research: sources/llvm-project/lldb/source/Utility/StringExtractorGDBRemote.cpp

## Purpose
Specializes `StringExtractor` for GDB remote protocol packets. It classifies server packets, categorizes responses, extracts error/status information, validates response shapes, and parses pid/tid specifiers.

## Important APIs/Data Structures
Important methods include `GetResponseType`, `GetServerPacketType`, `IsOKResponse`, `IsUnsupportedResponse`, `IsNormalResponse`, `IsErrorResponse`, `GetError`, `GetStatus`, `GetEscapedBinaryData`, validator setters, `ValidateResponse`, `CopyResponseValidator`, and `GetPidTid`.

## Control Flow
Response classification recognizes `OK`, ack/nack, unsupported empty packets, and `E..` errors including semicolon-delimited hex error strings. Packet classification switches on the first byte and then uses exact/prefix matching for many `q`, `Q`, `j`, `v`, breakpoint, memory, register, attach, and trace packets. Validators accept only configured response families.

## Dependencies
Depends on `StringExtractorGDBRemote.h`, `Status`, LLDB pid/tid constants, and C string/classification helpers.

## Integration Points
GDB remote communication layers can use enum packet types for dispatch. Trace packet names here connect to the trace JSON packet files in this work item.

## Risks
The classifier is order-sensitive: prefix matches must not shadow more specific packets. Some indexing assumes packet size after first-byte switches, so guard coverage matters. ASCII hex validation intentionally samples only the first 16 characters for large packets.

## Test/Build Signals
Tests should cover every response class, `E01;...` status decoding, common packet families, unknown/unimplemented packets, JSON/hex validators, escaped binary extraction, and pid/tid forms including `pPID.TID`, all-process/thread sentinels, zero rejection, and default PID.
