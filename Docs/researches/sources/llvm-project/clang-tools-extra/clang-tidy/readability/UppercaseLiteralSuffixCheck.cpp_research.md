# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/UppercaseLiteralSuffixCheck.cpp

## Purpose
Implements detection and optional rewriting of lowercase or non-preferred integer and floating literal suffixes.

## Important APIs/Data Structures
`NewSuffix` stores literal range, old suffix, and optional fix-it. `LiteralParameters` defines skip and suffix character sets for integer and float literals. Helpers compute macro-aware locations/ranges, choose configured replacement suffixes, and decide whether a literal suffix should be replaced. Options are `NewSuffixes` and `IgnoreMacros`.

## Control Flow
The constructor parses options and `storeOptions` serializes them. `registerMatchers` matches integer and floating literals excluding user-defined literals. `check` selects integer or float parsing parameters, extracts literal source text from spelling locations, finds suffix start after any float exponent skip, compares against uppercase or configured replacements, skips ignored macro cases, diagnoses the old suffix, and attaches a replacement fix-it when the source range can be fixed.

## Dependencies
Uses local AST and option utilities, AST matchers, source manager, lexer source text, optional values, and diagnostics.

## Integration Points
Registered as `readability-uppercase-literal-suffix`; header declares options and traversal policy.

## Risks
Suffix detection is lexical and must account for hex floats, MS integer suffixes, bit-precise suffixes, and complex suffixes. Macro-expanded literals may be diagnosable but not fixable depending on `IgnoreMacros` and `rangeCanBeFixed`.

## Test/Build Signals
Tests should cover integer and float suffix families, hex floats, user-defined literals, configured `NewSuffixes`, already-correct suffixes, no suffixes, macro expansions, and non-fixable macro ranges.
