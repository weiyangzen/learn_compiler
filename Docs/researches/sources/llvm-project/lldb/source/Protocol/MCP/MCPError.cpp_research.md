# Research: sources/llvm-project/lldb/source/Protocol/MCP/MCPError.cpp

## Purpose
This file implements MCP-specific LLVM error types. It provides a generic `MCPError` carrying a message and numeric code, plus `UnsupportedURI` for resource providers that cannot handle a URI.

## Important APIs and Data Structures
`MCPError` defines static `ID`, stores `m_message` and `m_error_code`, logs the message, and converts to `std::error_code` using the generic category. `UnsupportedURI` defines its own static `ID`, stores a URI, logs `unsupported uri: ...`, and converts to `llvm::inconvertibleErrorCode`.

## Control Flow
Errors are constructed with message/code or URI, then consumed by LLVM's `Error` machinery. Logging writes directly to a raw stream. Conversion is used when an `ErrorInfo` must become a `std::error_code`.

## Dependencies
The implementation depends on `lldb/Protocol/MCP/MCPError.h`, LLVM `Error`, LLVM raw streams, and `<system_error>`.

## Integration Points
`Server.cpp` checks `Expected<ReadResourceResult>::errorIsA<UnsupportedURI>()` to let multiple resource providers decline a URI before returning a final `MCPError` with resource-not-found semantics.

## Risks
`MCPError::convertToErrorCode` maps arbitrary protocol error codes into `std::generic_category`, which may not preserve JSON-RPC semantics outside LLVM error paths. `UnsupportedURI` is intentionally inconvertible, so callers must handle or consume it explicitly.

## Test/Build Signals
Tests should verify error type identification, log text, numeric code preservation for `MCPError`, and provider iteration behavior where `UnsupportedURI` is consumed and later providers are tried.
