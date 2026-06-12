# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/UseScopedLockCheck.h

## Purpose
Declares the scoped-lock modernization check.

## Important APIs/Data Structures
Stores `WarnOnSingleLocks` and `WarnOnUsingAndTypedef`. Declares helper methods for single locks, multiple lock groups, type source info, and using declarations.

## Control Flow
The check is enabled for C++17, uses source-spelled traversal, registers matchers, stores options, and dispatches diagnostics through helper methods.

## Dependencies
Includes `../ClangTidyCheck.h`, AST type traits/statement declarations, and `<optional>`.

## Integration Points
Registered as `modernize-use-scoped-lock`. Header documentation describes replacing `std::lock_guard` with C++17 `std::scoped_lock`.

## Risks
Separate helper methods imply distinct handling for declarations vs aliases; fixes need to keep these source ranges separate.

## Test/Build Signals
Build validates helper signatures and C++17 gate. Option tests should verify both warning toggles.
