# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/UnusedRaiiCheck.h

## Purpose
Declares the C++ check for temporary RAII objects that probably need names.

## Important APIs/data structures
The stateless class gates on C++, overrides matcher registration and diagnostics, and requests `TK_IgnoreUnlessSpelledInSource` traversal.

## Control flow
The header sets the traversal policy used by the implementation to focus on source-written constructs.

## Dependencies
Depends on `../ClangTidyCheck.h`.

## Integration points
Included by its implementation; module registration is not listed.

## Risks
No options are available to tune macro or last-statement suppression, which are hard-coded in the implementation.

## Test/build signals
Build validates traversal override; tests should inspect diagnostics and fix-its under C++.

## Additional scope note
The explicit traversal kind is important: the check is intended to reason about temporaries that users wrote, not compiler-synthesized construction nodes introduced during semantic analysis.
