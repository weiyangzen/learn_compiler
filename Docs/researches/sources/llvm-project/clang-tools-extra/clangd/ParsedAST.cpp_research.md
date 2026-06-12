# Research: sources/llvm-project/clang-tools-extra/clangd/ParsedAST.cpp

## Purpose
This file implements clangd translation-unit parsing. It prepares a Clang compiler instance, reuses and patches preambles, gathers diagnostics/includes/macros/tokens, runs clang-tidy and include-fixer hooks, applies include-cleaner diagnostics, and packages the result as `ParsedAST`.

## Important APIs/Data Structures
Important internals include `DeclTrackingASTConsumer`, `ClangdFrontendAction`, `ReplayPreamble`, `TidyDiagnosticGroups`, `applyWarningOptions()`, `getIncludeCleanerDiags()`, and `filterFastTidyChecks()`. `ParsedAST::build()` is the core API. The constructed object owns `CompilerInstance`, `FrontendAction`, `syntax::TokenBuffer`, `MainFileMacros`, pragma marks, diagnostics, include structure, pragma includes, top-level decls, and `HeuristicResolver`.

## Control Flow
`build()` creates a VFS, applies preamble stat cache if present, rejects unsupported input languages, disables delayed template parsing, initializes feature AST listeners and diagnostic storage, applies prerequisite module header-search options, creates and applies a full `PreamblePatch` when reusing a preamble, prepares the compiler instance, reads clang-tidy options, begins the source file, restores include-guard state, initializes clang-tidy checks and include-fixer, replays preamble includes, registers include/macro/pragma/token collectors, executes the frontend action, consumes tokens, sets traversal scope to main-file decls, runs AST-based clang-tidy matchers, finalizes diagnostics without destroying the AST, constructs `ParsedAST`, and appends include-cleaner diagnostics.

## Dependencies
The implementation depends on Clang frontend, AST, preprocessor, diagnostics, syntax token collection, clang-tidy modules/check factories, clangd config, feature modules, include-fixer, include-cleaner, preamble patching, indexing, formatting include insertion, and clangd logging/tracing.

## Integration Points
This file is the central parse pipeline for clangd features. It consumes `PreambleData` from `Preamble.cpp`, uses `PrerequisiteModules` from `ModulesBuilder`, feeds diagnostics to the LSP layer, provides AST/tokens to features like inlay hints, and integrates the index through include-fixer. `FeatureModule::ASTListener` hooks run before execution and on diagnostics.

## Risks
This code has sensitive lifetime management: it keeps an incomplete `FrontendAction` alive and manually handles EOF/diagnostic clients before destructor cleanup. Preamble patching can surface stale or translated diagnostics. clang-tidy behavior is intentionally partial for performance and replays only non-transitive includes. Diagnostic severity manipulation for include-fixer and clang-tidy emulation can diverge from full Clang behavior. Token collection must finish before clang-tidy checks that might preprocess. Many config knobs can suppress diagnostics or skip costly checks.

## Test/Build Signals
Tests should cover preamble reuse, stale preamble patching, clang-tidy warning enablement/suppression, include-fixer diagnostics, include-cleaner additions, feature listener callbacks, macros/pragma marks, traversal-scope filtering, unsupported input languages, and destructor cleanup. Build signals include Clang diagnostic/frontend API changes, clang-tidy factory changes, and token-buffer API changes.
