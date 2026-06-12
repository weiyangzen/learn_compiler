# Research: sources/llvm-project/lldb/source/Utility/VASprintf.cpp

## Purpose
Implements LLDB's `VASprintf` helper for formatting a `va_list` into an LLVM small vector. It gives callers a dynamically resizing `vsnprintf` wrapper.

## Important APIs/Data Structures
The single API is `lldb_private::VASprintf(llvm::SmallVectorImpl<char> &buf, const char *fmt, va_list args)`. It returns true on successful formatting and false when `vsnprintf` reports an encoding error.

## Control Flow
The function copies the `va_list`, resizes the buffer to its capacity, attempts `vsnprintf`, and, if the result does not fit, resizes to the exact required length plus terminator and retries with the copied arguments. On failure it stores `"<Encoding error>"`.

## Dependencies
Uses LLVM `SmallString`, `SmallVector`, and C varargs/stdio APIs.

## Integration Points
Used by `Status` and `Stream` formatting paths to support printf-style APIs backed by LLVM buffers.

## Risks
The function calls `va_end(args)` on the incoming `va_list`, so caller ownership expectations must match this contract. Initial buffer size depends on capacity, not current size. A null or invalid format is not guarded here.

## Test/Build Signals
Tests should cover fitting output, resizing output, encoding/format failure where practical, empty strings, and integration through `Stream::Printf` and `Status::FromErrorStringWithFormat`.
