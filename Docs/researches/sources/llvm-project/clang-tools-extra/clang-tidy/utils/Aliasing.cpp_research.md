# Research: sources/llvm-project/clang-tools-extra/clang-tidy/utils/Aliasing.cpp

## Purpose
Implements a conservative scan to determine whether a variable has a pointer or reference alias created within a function-like declaration body.

## Important APIs/Data Structures
The exported function is `hasPtrOrReferenceInFunc`. Internal helpers include `isAccessForVar`, `capturesByRef`, `isPtrOrReferenceForVar`, `hasPtrOrReferenceInStmt`, and `refersToEnclosingLambdaCaptureByRef`.

## Control Flow
The analysis checks special cases where a variable is referenced by address or reference: escaping block `__block` variables, reference variable initialization, unary address-of, lambda by-reference captures, and initializer-list entries that bind directly to reference-typed fields. It recursively traverses statement children and additionally checks whether a lambda call operator's enclosing lambda captures the variable by reference.

## Dependencies
Depends on `Aliasing.h`, Clang expression/decl classes, lambda capture metadata, and LLVM `any_of`.

## Integration Points
Used by checks that need to know whether later mutations through aliases could invalidate a local reasoning step, for example checks proposing constness or move/use transformations.

## Risks
The analysis is intentionally syntactic and conservative but not complete. It does not model all ways aliases can escape through calls, assignments, casts, or containers. `Func->getBody()` is assumed available when called.

## Test/Build Signals
Build signal comes from `clangTidyUtils`. Behavioral tests are expected through consumers that rely on alias detection for diagnostics.
