# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/NotNullTerminatedResultCheck.h

## Purpose
Declares the check for calls that may produce non-null-terminated string buffers.

## Important APIs/Data Structures
Declares option storage, AST matcher/check callbacks, PP callback registration, and private fix routines for memory handlers, `memcpy`, `memcpy_s`, `memchr`, `memmove`, `strerror_s`, `ncmp`, and `xfrm`. Private state stores `WantToUseSafeFunctions` and mutable `UseSafeFunctions`.

## Control Flow
The header exposes the implementation's dispatch structure: public callbacks identify matches and private methods perform family-specific diagnostics and fix-it generation.

## Dependencies
Depends on `../ClangTidyCheck.h` for the base class, diagnostic API, option storage types, and matcher callback signatures. Other dependencies are intentionally kept in the implementation file unless state types require them in the declaration.

## Integration Points
Included by the implementation and clang-tidy registration. The PP callback override is required because safe-function decisions depend on macros visible to the preprocessor.

## Risks
The mutable `UseSafeFunctions` state is derived during checking from macros and must stay consistent across translation-unit processing. Adding a new function family requires declaration and implementation updates.

## Test/Build Signals
Header build signals include correct override signatures for `registerPPCallbacks`, `storeOptions`, matcher/check callbacks, and availability of `DiagnosticBuilder`/`StringRef` types through clang-tidy headers.
