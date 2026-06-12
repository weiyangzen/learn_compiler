# Research: sources/llvm-project/flang/lib/Parser/tools.cpp

## Purpose

`tools.cpp` implements parse-tree utility functions that extract names, coindexed objects, assignment shape information, and final labels from parsed Fortran constructs. These helpers simplify later parser/semantic consumers that need common structural queries over parse-tree variants and wrappers.

## Important APIs and Data Structures

- `GetLastName()` overloads traverse names through structure components, data refs, substrings, designators, procedure designators, calls, function references, variables, and allocation objects.
- `GetFirstName()` overloads retrieve the base name for similar constructs plus entity declarations and OpenACC objects.
- `GetCoindexedNamedObject()` overloads find coindexed named objects in data refs, designators, variables, and allocation objects.
- `CheckForSingleVariableOnRHS()` detects whether an assignment RHS unwraps to a designator.
- `GetDesignatorNameIfDataRef()` returns a simple name from a designator when possible.
- `GetStatementLabel()` and `GetFinalLabel()` recover labels from execution constructs, blocks, OpenMP constructs, and OpenACC constructs.

## Control Flow

Most helpers recursively visit parse-tree variants with `common::visit`, following indirections and wrapper nodes until they reach a `Name`, `CoindexedNamedObject`, `Statement`, or terminal case. `GetFinalLabel()` walks to the last construct in a block and descends into relevant OpenMP/OpenACC nested block constructs to find the final executable label.

## Dependencies

The implementation depends on declarations in `flang/Parser/tools.h`, parse-tree type definitions, common visitor utilities, wrapper/union traits, and `Unwrap` helpers. It also references OpenMP/OpenACC parse-tree variants.

## Integration Points

These utilities are used by parser-adjacent and semantic code that needs source-level names or labels without duplicating parse-tree traversal logic. They connect generic parse-tree structures to analyses involving data references, procedure calls, coarray syntax, assignment classification, and labeled construct termination.

## Risks

Because these helpers return references into parse-tree nodes, callers must not outlive the owning parse tree. Adding new parse-tree alternatives without updating visitors can silently return null or miss labels. Final-label logic must stay aligned with OpenMP/OpenACC construct shapes to avoid misidentifying construct endpoints.

## Test and Build Signals

Signals include successful builds after parse-tree changes, semantic tests for structure components and procedure designators, coindexed object recognition, assignments with single-variable RHS, OpenMP/OpenACC block label handling, and no visitor exhaustiveness regressions.
