# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/AmbiguousSmartptrResetCallCheck.cpp

## Purpose
This implementation detects smart pointer reset calls that pass a raw pointer extracted from another smart pointer. It belongs to the `readability` clang-tidy area and participates in the normal ClangTidyCheck matcher/diagnostic lifecycle. The file is 123 lines long in this checkout.

## Important APIs/data structures
- includes `"AmbiguousSmartptrResetCallCheck.h"`, `"../utils/OptionsUtils.h"`, `"clang/AST/ASTContext.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`, `"clang/ASTMatchers/ASTMatchers.h"`, `"clang/Lex/Lexer.h"`
- defines methods: `llvm::all_of`, `AmbiguousSmartptrResetCallCheck::storeOptions`, `AmbiguousSmartptrResetCallCheck::registerMatchers`, `AmbiguousSmartptrResetCallCheck::check`, `FixItHint::CreateInsertion`, `FixItHint::CreateInsertion`, `FixItHint::CreateReplacement`, `FixItHint::CreateReplacement`, `FixItHint::CreateReplacement`, `AmbiguousSmartptrResetCallCheck::AmbiguousSmartptrResetCallCheck`, `Lexer::getAsCharRange`, `CharSourceRange::getCharRange`
- uses clang-tidy options: `Options.get("SmartPointers", DefaultSmartPointers))) {}`; `Options.store(Opts, "SmartPointers",`
- diagnostic: "ambiguous call to 'reset()' on a pointee of a smart pointer, prefer more explicit approach"
- diagnostic: "consider dereferencing smart pointer to call 'reset' method of the pointee here (* ) ."
- diagnostic: "ambiguous call to 'reset()' on a smart pointer with pointee that also has a 'reset()' method, prefer more explicit approach"
- diagnostic: "consider assigning the pointer to 'nullptr' here = nullptr"
- defines local AST matcher helpers with `AST_MATCHER`/`AST_MATCHER_P` macros.

## Control flow
- registers matcher: cxxMemberCallExpr( callee(ResetMethod), unless(hasAnyArgument(expr(unless(cxxDefaultArgExpr())))), anyOf(on(cxxOperatorCallExpr(hasOverloadedOperatorName("->"), hasArgument(0, SmartptrWithReset)) .bind("ArrowOp")), on(SmartptrWithReset))) .bind("MemberCall"), ...
- runs during AST matcher registration and binds matched nodes for `check` callbacks.
- the `check` path retrieves bound AST nodes, validates source locations and types, then emits diagnostics and optional fix-its.
- persists configurable options so `.clang-tidy` settings round-trip through clang-tidy configuration.

## Dependencies
- source-level include dependency `"AmbiguousSmartptrResetCallCheck.h"`
- source-level include dependency `"../utils/OptionsUtils.h"`
- source-level include dependency `"clang/AST/ASTContext.h"`
- source-level include dependency `"clang/ASTMatchers/ASTMatchFinder.h"`
- source-level include dependency `"clang/ASTMatchers/ASTMatchers.h"`
- source-level include dependency `"clang/Lex/Lexer.h"`
- depends on Clang AST matcher APIs for pattern detection.
- depends on lexer/source-manager utilities for precise source ranges and fix-it text.
- uses clang-tidy utility helpers from the local tooling support libraries.

## Integration points
- paired header declares `AmbiguousSmartptrResetCallCheck` for module registration and external construction by clang-tidy factories.

## Risks
- fix-it correctness depends on valid source ranges, spelling locations, and macro handling; bad ranges can produce invalid edits.
- language-standard gating affects whether matchers should run and whether suggested replacement APIs exist.
- type matching can create false positives/negatives around aliases, templates, dependent types, and implicit conversions.

## Test/build signals
- this research was limited to `sources/llvm-project/clang-tools-extra/clang-tidy/readability/AmbiguousSmartptrResetCallCheck.cpp` and did not inspect external tests or unlisted project files.
- implementation build signal is compile/link success through its module target plus clang-tidy runtime behavior when the registered check is enabled.
- diagnostic strings and fix-it paths should be covered by clang-tidy style regression tests, though those tests are outside the listed source set.
- option parsing should be tested with default and configured `.clang-tidy` values.
