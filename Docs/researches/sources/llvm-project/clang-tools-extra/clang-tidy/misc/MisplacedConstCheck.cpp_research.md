# Research: sources/llvm-project/clang-tools-extra/clang-tidy/misc/MisplacedConstCheck.cpp

## Purpose
Implements a check that warns when `const` is applied to a typedef or type alias of a pointer, producing a const pointer instead of a pointer to const.

## Important APIs/Data Structures
The matcher finds `ValueDecl` nodes whose type is const-qualified through a `typedefType` backed by a typedef or type alias whose underlying type is a pointer to non-const, non-function pointee. `guessAlternateQualification` constructs a diagnostic-only suggested type by moving const from the pointer to the pointee.

## Control Flow
`registerMatchers` binds both the value declaration and the alias declaration. `check` identifies whether the alias was a `typedef` or `type alias`, computes the canonical type and alternate qualification, emits the main diagnostic at the variable, and emits a note at the alias declaration.

## Dependencies
Uses clang AST matchers, `ASTContext`, `QualType`, `TypedefDecl`, and `TypeAliasDecl`.

## Integration Points
Registered as `misc-misplaced-const`; integrates only through AST diagnostics and does not produce fix-its.

## Risks
The alternate type is a best-effort message and not a source rewrite. Function pointer pointees are excluded to avoid confusing function type qualification.

## Test/Build Signals
Tests should cover typedefs, type aliases, function pointers, already-const pointees, and diagnostic wording for canonical and alternate types.
