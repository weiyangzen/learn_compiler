# Research: sources/llvm-project/clang-tools-extra/clang-tidy/ClangTidy.cpp

## Purpose
`ClangTidy.cpp` is the main execution and reporting implementation for clang-tidy. It builds check factories from registered modules, creates AST consumers, runs checks through `ClangTool`, bridges optional static-analyzer diagnostics into clang-tidy diagnostics, applies fixes, and exports replacement YAML.

## Important APIs/Data Structures
`ClangTidyASTConsumerFactory`, anonymous `ClangTidyASTConsumer`, `ErrorReporter`, `AnalyzerDiagnosticConsumer`, `runClangTidy()`, `handleErrors()`, `exportReplacements()`, `getCheckNames()`, `getCheckOptions()`, `filterCheckOptions()`, and `getAllChecksAndOptions()` are the important APIs. `FixBehaviour` controls whether warning fixes or note fixes can be applied. The file also instantiates `ClangTidyModuleRegistry` and, behind feature macros, the custom-check and static-analyzer bridges.

## Control Flow
`runClangTidy()` creates a `ClangTool`, installs argument adjusters for `ExtraArgsBefore`, `ExtraArgs`, `RemovedArgs`, and stripped plugins, wires a `ClangTidyDiagnosticConsumer`, then runs an `ASTFrontendAction`. For each translation unit, `createASTConsumer()` updates context state, creates enabled checks for the active language, configures `MatchFinder`, optional profiling, optional modular-header preprocessing, PP callbacks, AST matchers, and optional static-analyzer consumers. After diagnostics are collected, `handleErrors()` replays them through `ErrorReporter`, which prints messages, resolves replacement conflicts, formats around replacements, overwrites changed files, and counts warnings-as-errors.

## Dependencies
This file depends on clang Tooling, AST matchers, frontend actions, diagnostics, clang-format replacement cleanup, rewrite/fix-it support, LLVM VFS, process color detection, and optionally static analyzer headers and generated checker metadata. It also depends on sibling clang-tidy components: checks, modules, diagnostic consumer, profiling, options, and modular-header expansion.

## Integration Points
It is the core integration layer used by the clang-tidy executable and embedders. Registered modules contribute check factories through `ClangTidyModuleRegistry`; `ClangTidyContext` supplies options and diagnostic state; `CompilationDatabase` supplies compiler commands; `ClangTool` drives frontend invocations; exported replacements interoperate with tooling YAML consumers.

## Risks
Fix application has conflict handling but still skips unresolved overlaps or failed formatting. Argument removal is literal string removal, not semantic flag parsing. Static analyzer enablement adds core checkers whenever analyzer checks are selected. Modular-header expansion mutates compiler preprocessing behavior through an overlay filesystem. `Tool.run()` return status is not surfaced directly here; diagnostics are returned from the consumer.

## Test/Build Signals
Build signals are successful compilation with `clangTidy`, `clangTooling`, `clangASTMatchers`, optional static-analyzer support, and generated checker includes. Runtime/test signals include enabled check listing, profile output or JSON storage, replacement YAML export, applied-fix counts, warning-as-error counts, and clang-tidy tests that exercise fixes, analyzer diagnostics, aliases, module headers, and argument adjusters.

