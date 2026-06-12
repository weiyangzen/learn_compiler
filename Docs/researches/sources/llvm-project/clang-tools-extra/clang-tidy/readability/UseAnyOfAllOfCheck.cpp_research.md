# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/UseAnyOfAllOfCheck.cpp

## Purpose
Implements diagnostics for range-for loops that can be expressed as `std::any_of`, `std::all_of`, or C++20 `std::ranges` equivalents.

## Important APIs/Data Structures
Defines matcher `nextStmt` to inspect the statement immediately after a loop in a compound statement and matcher `isUnsafeTemporaryRangeInit` for prvalue range initializers. Helper `isViableLoop` uses `ExprMutationAnalyzer` to reject loops that mutate the loop variable or referenced declarations.

## Control Flow
`registerMatchers` matches range-for loops whose body returns true with a following false return for `any_of`, or body returns false with a following true return for `all_of`, excluding breaks, gotos, and contrary returns. It also records temporary range initializers. `check` selects the loop kind, rejects non-viable mutation cases, emits a replacement recommendation, and adds a note for unsafe temporary ranges, with C++20-specific wording about ranges algorithms.

## Dependencies
Uses AST matchers, AST context, `ExprMutationAnalyzer`, and compiler instance headers. It includes `IncludeInserter` in the header but this implementation only diagnoses and does not add includes.

## Integration Points
Registered as `readability-use-anyofallof`; header declares C++11 support.

## Risks
The implementation emits no full code replacement, only diagnostics. Mutation analysis is conservative and rejects loops mutating any referenced declaration in the body. Temporary range notes warn about unsafe direct reuse.

## Test/Build Signals
Tests should cover any_of/all_of loop shapes, final return adjacency, break/goto exclusions, contrary returns, mutations of loop variables and referenced variables, temporary ranges, and C++20 diagnostic wording.
