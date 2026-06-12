# Research: sources/llvm-project/lldb/include/lldb/Utility/VASPrintf.h

## Purpose
Declares LLDB's `VASprintf` helper for formatting `va_list` input into an LLVM small vector buffer.

## Important APIs/Data Structures
The sole API is `bool VASprintf(llvm::SmallVectorImpl<char> &buf, const char *fmt, va_list args)`.

## Control Flow
Callers pass an output buffer, printf-style format string, and active `va_list`; the implementation formats into the buffer and returns success/failure.

## Dependencies
Depends on LLVM `SmallVector` and C `<cstdarg>`.

## Integration Points
Used by LLDB stream/logging/status formatting paths that already operate with variadic C APIs but want LLVM-managed storage.

## Risks
Printf format correctness is unchecked at the type level. `va_list` reuse rules apply: callers should not assume the list remains consumable unless copied by the caller or implementation.

## Test/Build Signals
Tests should cover empty formats, long outputs that require buffer growth, invalid formatting failures, and NUL termination expectations.
