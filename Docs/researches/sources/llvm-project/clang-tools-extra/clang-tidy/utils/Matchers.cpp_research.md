# Research: sources/llvm-project/clang-tools-extra/clang-tidy/utils/Matchers.cpp

## Purpose
`Matchers.cpp` implements clang-tidy custom matcher support that cannot live entirely in the header.

## Important APIs/data structures
- `NotIdenticalStatementsPredicate::operator()` removes matcher bindings when a candidate statement differs from a previously bound statement.
- `MatchesAnyListedTypeNameMatcher` stores regexes and controls whether printed types are canonical.
- The type matcher prints a fully qualified, tag-suppressed, unwritten-scope-suppressed type name before regex matching.

## Control flow
Statement identity delegates to `utils::areStatementsIdentical()`. Type matching returns false for empty regex lists, builds a printing policy from the AST context, formats the unqualified type, and succeeds if any valid regex matches.

## Dependencies
The file depends on `Matchers.h`, local `ASTUtils`, Clang AST matchers, `PrintingPolicy`, and LLVM regex utilities.

## Integration points
`Matchers.h` exposes these matchers to clang-tidy checks. `UseRangesCheck.cpp` uses `isStatementIdenticalToBoundNode()` to ensure matching begin/end calls operate on the same expression.

## Risks
Regex validity is checked only during matching; invalid patterns silently do not match. Type-name matching is textual, so canonicalization and printing policy choices can affect results across typedefs, namespaces, and template aliases.

## Test/build signals
Tests should cover identical statement binding behavior, canonical vs non-canonical type regex matching, invalid regexes, and fully qualified names. Build coverage comes from any check including `Matchers.h`.
