# Research: sources/llvm-project/clang-tools-extra/clang-tidy/performance/PreferSingleCharOverloadsCheck.cpp

## Purpose
This implementation prefers character overloads over single-character string literals for selected string APIs. It belongs to the `performance` clang-tidy area and participates in the normal ClangTidyCheck matcher/diagnostic lifecycle. The file is 111 lines long in this checkout.

## Important APIs/data structures
- includes `"PreferSingleCharOverloadsCheck.h"`, `"../utils/CheckUtils.h"`, `"../utils/OptionsUtils.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`, `"llvm/Support/raw_ostream.h"`, `<optional>`
- defines methods: `PreferSingleCharOverloadsCheck::storeOptions`, `PreferSingleCharOverloadsCheck::registerMatchers`, `PreferSingleCharOverloadsCheck::check`, `FixItHint::CreateReplacement`, `PreferSingleCharOverloadsCheck::PreferSingleCharOverloadsCheck`, `utils::diagDeprecatedCheckAlias`
- uses clang-tidy options: `Options.get("StringLikeClasses",`; `Options.store(Opts, "StringLikeClasses",`
- diagnostic: "%0 called with a string literal consisting of "

## Control flow
- registers matcher: cxxMemberCallExpr( callee(functionDecl(InterestingStringFunction).bind("func")), anyOf(argumentCountIs(1), argumentCountIs(2)), hasArgument(0, SingleChar), on(StringExpr)), this)
- registers matcher: cxxOperatorCallExpr(hasOperatorName("+="), hasLHS(StringExpr), hasRHS(SingleChar), callee(functionDecl().bind("func"))), this)
- runs during AST matcher registration and binds matched nodes for `check` callbacks.
- the `check` path retrieves bound AST nodes, validates source locations and types, then emits diagnostics and optional fix-its.
- persists configurable options so `.clang-tidy` settings round-trip through clang-tidy configuration.

## Dependencies
- source-level include dependency `"PreferSingleCharOverloadsCheck.h"`
- source-level include dependency `"../utils/CheckUtils.h"`
- source-level include dependency `"../utils/OptionsUtils.h"`
- source-level include dependency `"clang/ASTMatchers/ASTMatchFinder.h"`
- source-level include dependency `"llvm/Support/raw_ostream.h"`
- source-level include dependency `<optional>`
- depends on Clang AST matcher APIs for pattern detection.
- uses clang-tidy utility helpers from the local tooling support libraries.

## Integration points
- paired header declares `PreferSingleCharOverloadsCheck` for module registration and external construction by clang-tidy factories.

## Risks
- fix-it correctness depends on valid source ranges, spelling locations, and macro handling; bad ranges can produce invalid edits.
- type matching can create false positives/negatives around aliases, templates, dependent types, and implicit conversions.

## Test/build signals
- this research was limited to `sources/llvm-project/clang-tools-extra/clang-tidy/performance/PreferSingleCharOverloadsCheck.cpp` and did not inspect external tests or unlisted project files.
- implementation build signal is compile/link success through its module target plus clang-tidy runtime behavior when the registered check is enabled.
- diagnostic strings and fix-it paths should be covered by clang-tidy style regression tests, though those tests are outside the listed source set.
- option parsing should be tested with default and configured `.clang-tidy` values.
