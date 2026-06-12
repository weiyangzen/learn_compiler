# Research: sources/llvm-project/clang-tools-extra/clang-tidy/llvm/FormatvStringCheck.h

## Purpose
Declares the LLVM clang-tidy check that validates `formatv` format strings.

## Important APIs/Data Structures
`FormatvStringCheck` derives from `ClangTidyCheck`, has a custom constructor, stores options, registers matchers, checks matches, and requests `TK_IgnoreUnlessSpelledInSource`. Private members are `Functions` and `AdditionalFunctions`.

## Control Flow
The class contract is option initialization, matcher registration for configured functions, then per-call validation. The traversal kind prevents diagnostics from implicit AST nodes.

## Dependencies
Depends on the clang-tidy base class and `<vector>` for configured function names.

## Integration Points
Included by `LLVMTidyModule.cpp` for factory registration and by the implementation. The documented option `AdditionalFunctions` is surfaced through `storeOptions`.

## Risks
Because `AdditionalFunctions` is stored as a `StringRef` from options storage, lifetime assumptions follow the clang-tidy options framework. Traversal-kind changes could alter duplicate or implicit diagnostics.

## Test/Build Signals
Compiled in the LLVM clang-tidy module. Tests should verify option persistence and that the check only runs for C++ inputs.
