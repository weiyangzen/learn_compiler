# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/AvoidUnconditionalPreprocessorIfCheck.cpp

## Purpose
This implementation detects preprocessor conditionals that are always enabled or disabled. It belongs to the `readability` clang-tidy area and participates in the normal ClangTidyCheck matcher/diagnostic lifecycle. The file is 106 lines long in this checkout.

## Important APIs/data structures
- includes `"AvoidUnconditionalPreprocessorIfCheck.h"`, `"../utils/LexerUtils.h"`, `"clang/AST/ASTContext.h"`, `"clang/Lex/PPCallbacks.h"`, `"clang/Lex/Preprocessor.h"`
- defines methods: `AvoidUnconditionalPreprocessorIfCheck::registerPPCallbacks`
- diagnostic: "preprocessor condition is always 'true', consider removing condition but leaving its contents"
- diagnostic: "preprocessor condition is always 'false', consider removing both the condition and its contents"

## Control flow
- hooks preprocessor callbacks through `registerPPCallbacks` for include/directive-level analysis.

## Dependencies
- source-level include dependency `"AvoidUnconditionalPreprocessorIfCheck.h"`
- source-level include dependency `"../utils/LexerUtils.h"`
- source-level include dependency `"clang/AST/ASTContext.h"`
- source-level include dependency `"clang/Lex/PPCallbacks.h"`
- source-level include dependency `"clang/Lex/Preprocessor.h"`
- depends on Clang AST matcher APIs for pattern detection.
- depends on lexer/source-manager utilities for precise source ranges and fix-it text.
- uses clang-tidy utility helpers from the local tooling support libraries.
- depends on preprocessor callback APIs instead of only AST traversal.

## Integration points
- paired header declares `AvoidUnconditionalPreprocessorIfCheck` for module registration and external construction by clang-tidy factories.
- integrates with preprocessing before semantic AST checks by observing includes or pragmas directly.

## Risks
- macro expansions require conservative handling to avoid diagnostics or fixes at misleading locations.
- language-standard gating affects whether matchers should run and whether suggested replacement APIs exist.

## Test/build signals
- this research was limited to `sources/llvm-project/clang-tools-extra/clang-tidy/readability/AvoidUnconditionalPreprocessorIfCheck.cpp` and did not inspect external tests or unlisted project files.
- implementation build signal is compile/link success through its module target plus clang-tidy runtime behavior when the registered check is enabled.
- diagnostic strings and fix-it paths should be covered by clang-tidy style regression tests, though those tests are outside the listed source set.
