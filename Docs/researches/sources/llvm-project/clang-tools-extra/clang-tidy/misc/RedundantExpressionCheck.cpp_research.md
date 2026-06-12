# Research: sources/llvm-project/clang-tools-extra/clang-tidy/misc/RedundantExpressionCheck.cpp

## Purpose
Implements `misc-redundant-expression`, a broad check for expressions that are equivalent, impossible, always true/false, ineffective, or otherwise redundant.

## Important APIs/Data Structures
Key helpers include `areEquivalentExpr` for structural expression comparison, range-reasoning functions for relational comparisons, bitwise/arithmetic canonicalization helpers, macro comparison safeguards, and `markDuplicateOperands` for nested associative operator duplicates. Custom matchers bind equivalent binary operands, duplicate nested operands, equivalent ternary arms, equivalent overloaded operator arguments, symbolic-plus-constant expressions, and relational expressions against constants.

## Control Flow
`registerMatchers` installs patterns for equivalent binary operands, nested logical/bitwise duplicates, equivalent ternary branches, overloaded operators, `!(a | b)` logical/bitwise confusion, ineffective `(x << n) & mask`, arithmetic/bitwise comparisons involving constants, and combined relational comparisons. `check` dispatches bound nodes to direct diagnostics and to `checkArithmeticExpr`, `checkBitwiseExpr`, and `checkRelationalExpr`, while applying macro, template-instantiation, unevaluated-context, floating-point, and overloaded-operator side-effect filters.

## Dependencies
Uses clang AST matchers, Clang lexer/source manager APIs, LLVM `APSInt`, `APInt`, bit vectors, formatting, and clang-tidy matcher utilities.

## Integration Points
Registered as `misc-redundant-expression`; all diagnostics are emitted through clang-tidy without options. Some diagnostics include fix-its, such as replacing logical `!` with bitwise `~`.

## Risks
Structural equivalence is conservative and intentionally excludes assignments and increment/decrement operations. Macro comparisons are fragile, and false positives are mitigated by banned macro names, macro textual checks, and unevaluated-context filters. Overloaded operators are skipped when arguments can be modified.

## Test/Build Signals
Tests should cover duplicate operands, nested duplicates, ternary duplicates, overloaded operators with const and non-const refs, arithmetic identities, bitmask contradictions, relational range subsumption, macro false-positive filters, floating-point equality special cases, and fix-it validity.
