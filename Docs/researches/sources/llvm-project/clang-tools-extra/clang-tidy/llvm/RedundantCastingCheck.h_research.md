# Research: sources/llvm-project/clang-tools-extra/clang-tidy/llvm/RedundantCastingCheck.h

## Purpose
Declares the LLVM redundant casting clang-tidy check.

## Important APIs/Data Structures
`RedundantCastingCheck` derives from `ClangTidyCheck`, overrides matcher registration and `check`, gates to C++, and requests `TK_IgnoreUnlessSpelledInSource`.

## Control Flow
The traversal policy is part of the control flow: redundant casts can differ by template instantiation, so warnings should be emitted for spelled template code rather than implicit instantiation artifacts.

## Dependencies
Depends on the clang-tidy base header and AST matcher result signatures.

## Integration Points
Registered by `LLVMTidyModule.cpp` as `llvm-redundant-casting`.

## Risks
Changing traversal kind risks duplicate or instantiation-specific diagnostics. The class has no persistent state, so behavior is implementation-driven.

## Test/Build Signals
Build signal is successful LLVM module compilation. Tests should verify C++ gating and lack of duplicate template-instantiation diagnostics.
