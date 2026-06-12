# Research: sources/llvm-project/clang-tools-extra/clang-tidy/llvmlibc/ImplementationInNamespaceCheck.h

## Purpose
Declares the LLVM libc implementation namespace check.

## Important APIs/Data Structures
`ImplementationInNamespaceCheck` derives from `ClangTidyCheck`, gates to C++, and overrides matcher registration and `check`.

## Control Flow
The class is a translation-unit matcher check with no persistent state.

## Dependencies
Depends on `../ClangTidyCheck.h` for clang-tidy base APIs.

## Integration Points
Registered as `llvmlibc-implementation-in-namespace` by the llvmlibc module.

## Risks
No options are exposed, so namespace policy changes require implementation or constants edits.

## Test/Build Signals
Build signal is successful module compilation and runtime registration.
