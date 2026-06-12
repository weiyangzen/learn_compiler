# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/ContainerDataPointerCheck.cpp

## Purpose
This implementation rewrites address-of-front/data idioms to direct container data calls. It belongs to the `readability` clang-tidy area and participates in the normal ClangTidyCheck matcher/diagnostic lifecycle. The file is 127 lines long in this checkout.

## Important APIs/data structures
- includes `"ContainerDataPointerCheck.h"`, `"../utils/Matchers.h"`, `"../utils/OptionsUtils.h"`, `"clang/Lex/Lexer.h"`
- defines methods: `ContainerDataPointerCheck::storeOptions`, `ContainerDataPointerCheck::registerMatchers`, `ContainerDataPointerCheck::check`, `ContainerDataPointerCheck::ContainerDataPointerCheck`, `Lexer::getSourceText`, `FixItHint::CreateReplacement`
- uses clang-tidy options: `Options.store(Opts, "IgnoredContainers",`; `Options.get("IgnoredContainers", ""))) {}`
- diagnostic: "'data' should be used for accessing the data pointer instead of taking the address of the 0-th element"

## Control flow
- registers matcher: unaryOperator( hasOperatorName("&"), hasUnaryOperand(expr( anyOf(cxxOperatorCallExpr(SubscriptOperator, argumentCountIs(2), hasArgument(0, ContainerExpr), hasArgument(1, Zero)), cxxMemberCallExpr(SubscriptOperator, on(ContainerExpr), argumentCountIs(1), hasArg...
- runs during AST matcher registration and binds matched nodes for `check` callbacks.
- the `check` path retrieves bound AST nodes, validates source locations and types, then emits diagnostics and optional fix-its.
- persists configurable options so `.clang-tidy` settings round-trip through clang-tidy configuration.

## Dependencies
- source-level include dependency `"ContainerDataPointerCheck.h"`
- source-level include dependency `"../utils/Matchers.h"`
- source-level include dependency `"../utils/OptionsUtils.h"`
- source-level include dependency `"clang/Lex/Lexer.h"`
- depends on Clang AST matcher APIs for pattern detection.
- depends on lexer/source-manager utilities for precise source ranges and fix-it text.
- uses clang-tidy utility helpers from the local tooling support libraries.

## Integration points
- paired header declares `ContainerDataPointerCheck` for module registration and external construction by clang-tidy factories.

## Risks
- fix-it correctness depends on valid source ranges, spelling locations, and macro handling; bad ranges can produce invalid edits.
- language-standard gating affects whether matchers should run and whether suggested replacement APIs exist.
- type matching can create false positives/negatives around aliases, templates, dependent types, and implicit conversions.

## Test/build signals
- this research was limited to `sources/llvm-project/clang-tools-extra/clang-tidy/readability/ContainerDataPointerCheck.cpp` and did not inspect external tests or unlisted project files.
- implementation build signal is compile/link success through its module target plus clang-tidy runtime behavior when the registered check is enabled.
- diagnostic strings and fix-it paths should be covered by clang-tidy style regression tests, though those tests are outside the listed source set.
- option parsing should be tested with default and configured `.clang-tidy` values.
