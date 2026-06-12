# Research: sources/llvm-project/clang-tools-extra/clang-tidy/performance/MoveConstArgCheck.cpp

## Purpose
This implementation detects ineffective or misleading std::move calls, especially on const objects, trivially copyable values, and already-rvalue arguments. It belongs to the `performance` clang-tidy area and participates in the normal ClangTidyCheck matcher/diagnostic lifecycle. The file is 236 lines long in this checkout.

## Important APIs/data structures
- includes `"MoveConstArgCheck.h"`, `"clang/Lex/Lexer.h"`
- defines methods: `FixItHint::CreateRemoval`, `MoveConstArgCheck::storeOptions`, `MoveConstArgCheck::registerMatchers`, `MoveConstArgCheck::check`, `CharSourceRange::getCharRange`, `CharSourceRange::getCharRange`, `CharSourceRange::getCharRange`, `Lexer::makeFileCharRange`
- uses clang-tidy options: `Options.store(Opts, "CheckTriviallyCopyableMove", CheckTriviallyCopyableMove)`; `Options.store(Opts, "CheckMoveToConstRef", CheckMoveToConstRef)`
- diagnostic: "std::move of the %select{|const }0 %select{expression|variable %5}1 %select{|of the trivially-copyable type %6 }2"
- diagnostic: "consider changing the %ordinal0 parameter of %1 from %2 to '%3'"
- diagnostic: "passing result of std::move() as a const reference "
- diagnostic: "%0 is not move %select{|assignable}1%select{|/}2%select{|constructible}3"

## Control flow
- registers matcher: expr(anyOf( castExpr(hasSourceExpression(MoveCallMatcher)), cxxConstructExpr(hasDeclaration(cxxConstructorDecl(anyOf( isCopyConstructor(), isMoveConstructor()))), hasArgument(0, MoveCallMatcher)))), this)
- registers matcher: invocation(anyOf(ArgumentWithParamMatcher, ArgumentWithParamTypeMatcher)) .bind("receiving-expr"), this)
- runs during AST matcher registration and binds matched nodes for `check` callbacks.
- the `check` path retrieves bound AST nodes, validates source locations and types, then emits diagnostics and optional fix-its.
- persists configurable options so `.clang-tidy` settings round-trip through clang-tidy configuration.

## Dependencies
- source-level include dependency `"MoveConstArgCheck.h"`
- source-level include dependency `"clang/Lex/Lexer.h"`
- depends on Clang AST matcher APIs for pattern detection.
- depends on lexer/source-manager utilities for precise source ranges and fix-it text.

## Integration points
- paired header declares `MoveConstArgCheck` for module registration and external construction by clang-tidy factories.

## Risks
- fix-it correctness depends on valid source ranges, spelling locations, and macro handling; bad ranges can produce invalid edits.
- language-standard gating affects whether matchers should run and whether suggested replacement APIs exist.
- type matching can create false positives/negatives around aliases, templates, dependent types, and implicit conversions.

## Test/build signals
- this research was limited to `sources/llvm-project/clang-tools-extra/clang-tidy/performance/MoveConstArgCheck.cpp` and did not inspect external tests or unlisted project files.
- implementation build signal is compile/link success through its module target plus clang-tidy runtime behavior when the registered check is enabled.
- diagnostic strings and fix-it paths should be covered by clang-tidy style regression tests, though those tests are outside the listed source set.
- option parsing should be tested with default and configured `.clang-tidy` values.
