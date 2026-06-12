# Research: sources/llvm-project/lldb/include/lldb/Utility/UnimplementedError.h

## Purpose
Declares a small LLVM error type used to report unsupported or not-yet-implemented functionality.

## Important APIs/Data Structures
`UnimplementedError` derives from `llvm::ErrorInfo<UnimplementedError>`, stores an optional message, defines static `ID`, overrides `log`, and maps to `llvm::errc::not_supported`.

## Control Flow
Code returns `llvm::make_error<UnimplementedError>()` or the message-bearing constructor. LLVM error handling prints the custom message or "Not implemented" and converts to a standard error code when needed.

## Dependencies
Depends on LLVM `Error` and `Errc`.

## Integration Points
Used in APIs that already return `llvm::Error` and need to signal unsupported features without inventing subsystem-specific statuses.

## Risks
It is intentionally generic; overuse can hide more actionable failure reasons. The static `ID` must be defined in an implementation file.

## Test/Build Signals
Tests should verify message logging and error-code conversion. Build failures usually indicate missing `ID` definition or incorrect LLVM error handling.
