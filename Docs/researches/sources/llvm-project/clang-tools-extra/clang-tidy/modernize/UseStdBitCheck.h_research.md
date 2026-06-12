# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/UseStdBitCheck.h

## Purpose
Declares the C++20 `UseStdBitCheck` for replacing hand-written bit operations with standard `<bit>` algorithms.

## Important APIs/Data Structures
The class owns `utils::IncludeInserter IncludeInserter` and `const bool HonorIntPromotion`, and overrides matcher, diagnostic, preprocessor callback, option storage, language support, and traversal hooks.

## Control Flow
The header sets up the public clang-tidy lifecycle; all pattern detection and fix-it generation are implemented in the `.cpp`.

## Dependencies
Depends on `ClangTidyCheck` and `utils/IncludeInserter.h`.

## Integration Points
Integrated with clang-tidy option plumbing through `IncludeStyle` and `HonorIntPromotion`, and gated to `LangOpts.CPlusPlus20`.

## Risks
The stored `HonorIntPromotion` flag is immutable after construction, so configuration must be finalized before the check runs.

## Test/Build Signals
Build signal is successful linkage with tidy utilities. Tests should validate option serialization and include style behavior.
