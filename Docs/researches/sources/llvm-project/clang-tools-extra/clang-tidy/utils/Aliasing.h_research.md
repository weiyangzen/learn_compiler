# Research: sources/llvm-project/clang-tools-extra/clang-tidy/utils/Aliasing.h

## Purpose
Declares utility support for detecting whether a variable has a pointer or reference alias inside a function body.

## Important APIs/Data Structures
Exports `bool hasPtrOrReferenceInFunc(const Decl *Func, const ValueDecl *Var);`.

## Control Flow
No runtime control flow exists in the header. The contract states that the function returns true when `Var` is referenced by a pointer or reference created in `Func`.

## Dependencies
Includes `clang/AST/Decl.h` for `Decl` and `ValueDecl`.

## Integration Points
Part of the `clangTidyUtils` API for checks that need conservative alias-awareness.

## Risks
The declaration does not express nullability or body-availability preconditions. Callers need to pass declarations appropriate for body traversal.

## Test/Build Signals
Compilation of the utility library validates the declaration. Functional signals are indirect via checks using alias analysis.
