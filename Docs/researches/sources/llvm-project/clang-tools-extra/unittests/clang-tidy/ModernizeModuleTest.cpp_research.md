# Research: sources/llvm-project/clang-tools-extra/unittests/clang-tidy/ModernizeModuleTest.cpp

## Purpose
This file tests modernize-module matcher helpers, especially the machinery for matching known container-like types and computing source token sizes. It is parameterized to cover many standard-library, LLVM, and Abseil-like type spellings without repeating fixture code.

## Important APIs/data structures
- `MatchParam` and `SizeParam` describe parameterized matcher and token-size cases.
- `MatcherTest` and `SizeTest` are GoogleTest parameterized fixtures.
- Test data includes expected matching outcomes for recognized containers/views and expected token-size values for type spellings.
- The file uses clang-tidy test helpers to parse snippets and inspect matcher results.

## Control flow
- Parameter lists instantiate many `MatchParam` and `SizeParam` cases.
- `TEST_P(MatcherTest, MatchResult)` builds code from each parameter, runs the relevant matcher, and compares whether the expected node is found.
- `TEST_P(SizeTest, TokenSize)` checks that token-size computation matches the expected width for the parameter.

## Dependencies
- Depends on clang AST matchers, modernize check helper utilities, clang-tidy testing support, LLVM string types, and GoogleTest parameterization.
- Test snippets model enough declarations to avoid requiring real standard-library or third-party headers.

## Integration points
- Supports modernize checks that need to recognize container APIs or compute rewrite ranges reliably.
- Parameterized data acts as a compact contract for type-recognition behavior shared by multiple modernize checks.

## Risks
- Adding or removing recognized types can require careful updates to parameter expectations.
- Token-size tests can fail from lexer changes even when semantic matching remains correct.
- Synthetic type declarations must stay representative enough for the matchers used by production checks.

## Test/build signals
- Build signal: parameterized GoogleTest cases compile with the modernize helper headers.
- Runtime signal: all matcher-result and token-size parameter instances pass.
