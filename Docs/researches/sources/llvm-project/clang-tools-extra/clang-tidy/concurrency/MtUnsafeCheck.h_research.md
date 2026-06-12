# Research: sources/llvm-project/clang-tools-extra/clang-tidy/concurrency/MtUnsafeCheck.h

## Purpose
Declares the concurrency check that rejects configured sets of non-thread-safe functions.

## Important APIs/data structures
Defines enum class `FunctionSet { Posix, Glibc, Any }`, stores `FuncSet`, and overrides option storage, matcher registration, and diagnostics.

## Control flow
The implementation maps option strings to this enum and selects the corresponding static function list.

## Dependencies
Depends on clang-tidy base check APIs.

## Integration points
Included by the implementation and concurrency module registration.

## Risks
Enum option mapping must remain synchronized with accepted configuration strings.

## Test/build signals
Build signals include enum mapping specialization in the `.cpp`; tests should verify option serialization.

## Additional scope note
The `FunctionSet` enum is the key data structure because it converts a broad policy into three stable user-facing modes: POSIX, glibc, or both.
