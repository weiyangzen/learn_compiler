# Research: sources/llvm-project/lldb/include/lldb/Utility/StringExtractorGDBRemote.h

## Purpose
`StringExtractorGDBRemote` specializes `StringExtractor` for GDB remote protocol packets. It classifies server packet types, validates responses, decodes error/OK/unsupported states, extracts escaped binary data, and parses process/thread id tuples.

## Important APIs/Data Structures
The class defines `ResponseValidatorCallback`, stores a callback baton, and exposes `ValidateResponse`, `CopyResponseValidator`, and validator setup helpers for OK/error/unsupported, ASCII hex bytes, and JSON responses. `ServerPacketType` enumerates many GDB remote packet families. `ResponseType` classifies unsupported, ACK, NACK, error, OK, and normal response packets. APIs include `IsOKResponse`, `IsUnsupportedResponse`, `IsNormalResponse`, `IsErrorResponse`, `GetError`, `GetEscapedBinaryData`, constants for all processes/threads, and `GetPidTid`.

## Control Flow
GDB remote code receives a packet string, constructs the extractor, optionally installs or copies a validator, then checks response type before decoding payload-specific fields. Escaped binary decoding consumes protocol escape sequences into a plain byte string. Pid/tid parsing interprets remote identifiers, including all-process/all-thread sentinels.

## Dependencies
The header depends on `Status`, `StringExtractor`, LLVM `StringRef`, and standard optional/string/cstddef/cstdint.

## Integration Points
It is a central helper for the gdb-remote client and server protocol implementation, packet feature negotiation, remote errors, stop replies, memory/register packet parsing, and structured JSON response validation.

## Risks
The large packet enum must stay aligned with protocol support. Misclassifying errors, unsupported packets, or acknowledgements can break negotiation and retry behavior. Escaped binary and pid/tid parsing are protocol-sensitive and must reject malformed packets safely.

## Test/Build Signals
Tests should cover every response type, validator modes, common packet names, error code extraction, escaped binary data, pid/tid parsing including all sentinels, malformed input, and integration with real gdb-remote packet exchanges.
