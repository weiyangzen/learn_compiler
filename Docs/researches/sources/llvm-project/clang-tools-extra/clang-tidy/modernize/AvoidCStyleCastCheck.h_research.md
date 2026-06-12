# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/AvoidCStyleCastCheck.h

## Purpose
Declares the check that finds C-style casts and selected functional casts and reports modern C++ alternatives.

## Important APIs/data structures
`AvoidCStyleCastCheck` derives from `ClangTidyCheck`, has an inline constructor, and overrides `registerMatchers`, `check`, and `getCheckTraversalKind`.

## Control flow
The implementation owns all matcher and replacement logic. Traversal uses `TK_IgnoreUnlessSpelledInSource` so diagnostics target user-written casts.

## Dependencies
Only depends on `../ClangTidyCheck.h` at declaration time.

## Integration points
Registered in the modernize clang-tidy module. The class has no options.

## Risks
No language-support override is declared; the implementation performs C++-specific filtering internally while still diagnosing redundant same-type casts in broader contexts.

## Test/build signals
Build should validate virtual method signatures. Tests should assert source-spelled traversal and absence of configuration options.
