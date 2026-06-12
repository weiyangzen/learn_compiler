# Research: sources/llvm-project/clang-tools-extra/clang-tidy/llvm/UseVectorUtilsCheck.h

## Purpose
Declares the LLVM vector utility migration check.

## Important APIs/Data Structures
`UseVectorUtilsCheck` derives from `ClangTidyCheck`, declares a custom constructor, PP callback registration, matcher registration, `check`, C++ gating, and a private `utils::IncludeInserter` member.

## Control Flow
The lifecycle combines preprocessing and AST matching: the include inserter observes includes during preprocessing, then the matcher emits replacements and optional include fix-its.

## Dependencies
Depends on `../ClangTidyCheck.h` and `../utils/IncludeInserter.h`.

## Integration Points
Registered in the LLVM module as `llvm-use-vector-utils`.

## Risks
The private inserter must be initialized consistently with LLVM include sorting. Removing PP callback registration would leave rewrite diagnostics without include fix-its.

## Test/Build Signals
Build signal is successful compilation and linking with clang-tidy utilities. Tests should verify include insertion behavior.
