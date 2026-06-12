# Research: sources/llvm-project/clang-tools-extra/clang-tidy/llvmlibc/InlineFunctionDeclCheck.h

## Purpose
Declares the LLVM libc inline-function macro check.

## Important APIs/Data Structures
`InlineFunctionDeclCheck` derives from `ClangTidyCheck`, has a constructor, gates to C++, overrides matcher registration and `check`, and requests `TK_IgnoreUnlessSpelledInSource`.

## Control Flow
The declaration supports a matcher-based check that ignores implicit functions and inserts a source-level macro where needed.

## Dependencies
Depends on `../ClangTidyCheck.h`.

## Integration Points
Registered as `llvmlibc-inline-function-decl` by `LLVMLibcTidyModule.cpp`.

## Risks
Changing traversal kind could cause diagnostics on implicit constructors/destructors. The documented check URL includes `inline-function-decl-check`, while the registered name omits the final `-check`.

## Test/Build Signals
Build signal is successful llvmlibc module compilation. Tests should verify C++ gating and no diagnostics for implicit lambda methods.
