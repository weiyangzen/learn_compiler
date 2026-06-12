# Research: sources/llvm-project/clang-tools-extra/clangd/tool/Check.cpp

## Purpose
`Check.cpp` implements `clangd --check`, an isolated self-diagnostic mode that simulates opening one source file without an editor, LSP transport, background indexing, or normal request concurrency. It is intended to reproduce parse, preamble, indexing, clang-tidy, and feature crashes or configuration problems with detailed logging.

## Important APIs/Data Structures
The exported API is `bool check(StringRef File, const ThreadsafeFS &TFS, const ClangdLSPServer::Options &Opts)`, declared in `ClangdMain.cpp` and called from check mode. Hidden command-line options include `--check-lines`, `--check-locations`, `--check-completion`, `--check-warnings`, and `--check-tidy-time`. The central data structure is the local `Checker` pipeline, which owns the selected `CompileCommand`, `GlobalCompilationDatabase` stack, `ParseInputs`, `CompilerInvocation`, `FormatStyle`, optional modules builder, `PreambleData`, `ParsedAST`, and a `FileIndex`.

## Control Flow
`check()` parses optional line limits, synthesizes a temporary sample file when no filename is supplied, installs a small override config, creates a configured clangd context, and runs `Checker`. `Checker::buildCommand()` loads the directory-based compilation database through an `OverlayCDB` and command mangler. `buildInvocation()` reads contents, constructs `ParseInputs`, builds the `CompilerInvocation`, records invocation diagnostics, and discovers format style. `buildAST()` builds the preamble, indexes headers if enabled, builds the main AST, indexes the main file, and optionally times clang-tidy checks. The final phases build inlay hints, semantic highlighting, and, when enabled, per-token feature probes such as tweaks, definition lookup, hover, document highlights, and completion.

## Dependencies
The file depends on clangd parsing, diagnostics, config, compilation database, clang-tidy, hover, inlay hints, semantic highlighting, xrefs, tweak, preamble, file-index, and thread-safe filesystem components. It also uses Clang `CompilerInvocation`, `ASTContext`, formatting support, and LLVM command-line, path, process-time, and container utilities.

## Integration Points
`ClangdMain.cpp` enters this file when `--check` is present and passes the same high-level `ClangdLSPServer::Options` used by the server path. The checker reuses clangd's production code paths for compile-command discovery, command mangling, config application, preamble/AST construction, dynamic indexing, clang-tidy configuration, and language features, making it a narrow diagnostic harness rather than a separate parser.

## Risks
The checker intentionally exercises many features at many token locations, so large files and `--check-completion` can be slow. Per-token verbose logging can expose source text in bug reports. Timing clang-tidy checks is sensitive to CPU noise and debug/assert builds. The hidden check options bypass normal LSP behavior, so success here does not validate request scheduling, editor document state, or background indexing.

## Test/Build Signals
Build signals are successful compilation and linkage with clangd, clang-tidy, include-cleaner, and indexing libraries. Runtime success is `clangd --check=<file>` logging compile command, cc1 args, preamble/AST construction, feature passes, and `All checks completed, 0 errors`; failure paths include unresolved source reads, command-line parse errors, preamble/AST build failures, or diagnostic error counts.
