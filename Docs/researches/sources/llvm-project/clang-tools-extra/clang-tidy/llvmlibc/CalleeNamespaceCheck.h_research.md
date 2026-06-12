# Research: sources/llvm-project/clang-tools-extra/clang-tidy/llvmlibc/CalleeNamespaceCheck.h

## Purpose
Declares the LLVM libc callee namespace check.

## Important APIs/Data Structures
`CalleeNamespaceCheck` derives from `ClangTidyCheck`, gates to C++, and overrides matcher registration and `check`.

## Control Flow
The header defines a standard matcher lifecycle for validating referenced function declarations.

## Dependencies
Depends on `../ClangTidyCheck.h`.

## Integration Points
Registered in `LLVMLibcTidyModule.cpp` as `llvmlibc-callee-namespace`.

## Risks
The declaration has no state; policy lives in constants and implementation allowlists.

## Test/Build Signals
Build signal is successful llvmlibc module compilation and check-name registration.
