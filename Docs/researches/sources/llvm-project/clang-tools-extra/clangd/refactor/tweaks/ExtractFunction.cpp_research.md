# Research: sources/llvm-project/clang-tools-extra/clangd/refactor/tweaks/ExtractFunction.cpp

## Purpose
Implements the `ExtractFunction` tweak that extracts selected statements into a new function and replaces the original statements with a call.

## Important APIs/data structures
- `ExtractionZone` describes the selected root statements, enclosing function, source ranges, and insertion point.
- `NewFunction` stores generated function name, return type, parameters, contexts, qualifiers, semicolon policy, and rendering helpers.
- `CapturedZoneInfo` records declarations/references by zone, returns, and broken control flow.
- `ExtractFunction : public Tweak` owns the prepared `ExtractionZone`.

## Control flow
`prepare` requires C++, identifies a set of fully selected root statements with a common unselected parent, finds a non-templated enclosing function body, rejects conditional returns and declaration hoisting needs, and stores the zone. `apply` captures zone information with a recursive AST visitor, rejects unbound break/continue and too-complex parameter/return cases, computes semicolon policy, builds the new function model, creates replacements for the function definition, original call, and optional forward declaration, and returns main- or multi-file edits.

## Dependencies
Depends on clangd AST/reference/source/tweak utilities, Clang AST declarations/statements/recursive visitor, Clang tooling source-extraction semicolon policy, source manager, and tooling replacements.

## Integration points
Registered as a refactor tweak. It uses `findExplicitReferences` and `printType` to derive parameters and output types, and it can insert a forward declaration when extracting from an out-of-line function definition.

## Risks
The implementation is intentionally limited: only statements, no templated functions, no lambda extraction, no declaration hoisting, all captured variables are l-value references, void returns unless the extracted code always returns, and rudimentary control-flow analysis. Generated name is fixed as `extracted`, so conflicts are possible outside this file's checks.

## Test/build signals
Tests should cover root-statement selection, multi-statement ranges, semicolon policy, parameters and ordering, always-returning zones, broken break/continue rejection, hoisting rejection, out-of-line method forward declaration, static/const/constexpr propagation, and unsupported templates/lambdas.
