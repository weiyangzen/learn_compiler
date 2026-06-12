# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/RedundantVoidArgCheck.h

## Purpose
Declares the redundant void argument list check.

## Important APIs/Data Structures
`RedundantVoidArgCheck` derives from `ClangTidyCheck`, has an inline constructor, gates on `LangOpts.CPlusPlus || LangOpts.C23`, and requests source-spelled traversal.

## Control Flow
The header defines the check lifecycle through `registerMatchers` and `check` overrides.

## Dependencies
Includes `../ClangTidyCheck.h`.

## Integration Points
Registered under `modernize-redundant-void-arg`. The examples in the comment describe the expected transformations for functions, pointers, typedefs, constructors, and destructors.

## Risks
Language gating is important because `f(void)` is not redundant in older C standards. Header and implementation must agree on traversal to avoid implicit function type matches.

## Test/Build Signals
Build confirms override signatures. Tests should verify the language-mode gate and the examples listed in the header comment.
