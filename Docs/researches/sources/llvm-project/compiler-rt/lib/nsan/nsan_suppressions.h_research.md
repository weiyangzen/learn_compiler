# Research: sources/llvm-project/compiler-rt/lib/nsan/nsan_suppressions.h

## Purpose
This header declares NSan suppression support for floating-point comparison and consistency diagnostics.

## Important APIs/Data Structures
`CheckKind` distinguishes `Fcmp` and `Consistency` suppression classes. Public APIs are `InitializeSuppressions()` and `GetSuppressionForStack(const StackTrace *, CheckKind)`, returning a sanitizer `Suppression *` when a stack matches.

## Control Flow
The header does not implement flow. It establishes the contract that diagnostics can query suppressions by stack and check kind.

## Dependencies
It depends on `sanitizer_common/sanitizer_suppressions.h`; stacktrace types are referenced through sanitizer namespace declarations available from included headers.

## Integration Points
`nsan.cpp` calls `GetSuppressionForStack` before printing consistency and fcmp warnings. `nsan_suppressions.cpp` initializes the suppression context from flags and weak defaults.

## Risks
The enum order must match the suppression type array in the implementation. Adding a new check kind requires updating both the enum and implementation array.

## Test/Build Signals
Compilation catches missing declarations. Runtime validation requires suppression files or default suppressions that match functions, files, or modules and suppress the expected warning type.
