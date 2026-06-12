# Research: sources/llvm-project/clang-tools-extra/clang-tidy/performance/UnnecessaryValueParamCheck.cpp

## Purpose
This implementation detects by-value parameters that are only read and should be passed by const reference. It belongs to the `performance` clang-tidy area and participates in the normal ClangTidyCheck matcher/diagnostic lifecycle. The file is 191 lines long in this checkout.

## Important APIs/data structures
- includes `"UnnecessaryValueParamCheck.h"`, `"../utils/DeclRefExprUtils.h"`, `"../utils/FixItHintUtils.h"`, `"../utils/Matchers.h"`, `"../utils/OptionsUtils.h"`, `"../utils/TypeTraits.h"`, `"clang/Frontend/CompilerInstance.h"`, `"clang/Lex/Lexer.h"`, and 2 more
- defines methods: `llvm::Twine`, `UnnecessaryValueParamCheck::registerMatchers`, `UnnecessaryValueParamCheck::check`, `UnnecessaryValueParamCheck::registerPPCallbacks`, `UnnecessaryValueParamCheck::storeOptions`, `UnnecessaryValueParamCheck::onEndOfTranslationUnit`, `UnnecessaryValueParamCheck::handleConstRefFix`, `UnnecessaryValueParamCheck::handleMoveFix`, `FixItHint::CreateInsertion`, `UnnecessaryValueParamCheck::UnnecessaryValueParamCheck`, `matchers::matchesAnyListedRegexName`, `FunctionParmMutationAnalyzer::getFunctionParmMutationAnalyzer`, and 1 more
- uses clang-tidy options: `Options.get("AllowedTypes", ""))),`; `Options.get("IgnoreCoroutines", true)) {}`; `Options.store(Opts, "IncludeStyle", Inserter.getStyle())`; `Options.store(Opts, "AllowedTypes",`; `Options.store(Opts, "IgnoreCoroutines", IgnoreCoroutines)`
- diagnostic: "the %select{|const qualified }0parameter %1 of type %2 is copied for each "

## Control flow
- registers matcher: traverse(TK_AsIs, functionDecl( hasBody(IgnoreCoroutines ? stmt(unless(coroutineBodyStmt())) : stmt()), isDefinition(), unless(isImplicit()), unless(cxxMethodDecl(anyOf(isOverride(), isFinal()))), has(typeLoc(forEach(ExpensiveValueParamDecl))), decl().bind("fu...
- hooks preprocessor callbacks through `registerPPCallbacks` for include/directive-level analysis.
- runs during AST matcher registration and binds matched nodes for `check` callbacks.
- the `check` path retrieves bound AST nodes, validates source locations and types, then emits diagnostics and optional fix-its.
- persists configurable options so `.clang-tidy` settings round-trip through clang-tidy configuration.

## Dependencies
- source-level include dependency `"UnnecessaryValueParamCheck.h"`
- source-level include dependency `"../utils/DeclRefExprUtils.h"`
- source-level include dependency `"../utils/FixItHintUtils.h"`
- source-level include dependency `"../utils/Matchers.h"`
- source-level include dependency `"../utils/OptionsUtils.h"`
- source-level include dependency `"../utils/TypeTraits.h"`
- source-level include dependency `"clang/Frontend/CompilerInstance.h"`
- source-level include dependency `"clang/Lex/Lexer.h"`
- source-level include dependency `"clang/Lex/Preprocessor.h"`
- source-level include dependency `<optional>`
- depends on Clang AST matcher APIs for pattern detection.
- depends on lexer/source-manager utilities for precise source ranges and fix-it text.
- uses clang-tidy utility helpers from the local tooling support libraries.
- depends on preprocessor callback APIs instead of only AST traversal.

## Integration points
- paired header declares `UnnecessaryValueParamCheck` for module registration and external construction by clang-tidy factories.
- integrates with preprocessing before semantic AST checks by observing includes or pragmas directly.

## Risks
- fix-it correctness depends on valid source ranges, spelling locations, and macro handling; bad ranges can produce invalid edits.
- macro expansions require conservative handling to avoid diagnostics or fixes at misleading locations.
- language-standard gating affects whether matchers should run and whether suggested replacement APIs exist.
- type matching can create false positives/negatives around aliases, templates, dependent types, and implicit conversions.

## Test/build signals
- this research was limited to `sources/llvm-project/clang-tools-extra/clang-tidy/performance/UnnecessaryValueParamCheck.cpp` and did not inspect external tests or unlisted project files.
- implementation build signal is compile/link success through its module target plus clang-tidy runtime behavior when the registered check is enabled.
- diagnostic strings and fix-it paths should be covered by clang-tidy style regression tests, though those tests are outside the listed source set.
- option parsing should be tested with default and configured `.clang-tidy` values.
