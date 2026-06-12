# Research: sources/llvm-project/clang-tools-extra/clang-change-namespace/tool/ClangChangeNamespace.cpp

## Purpose

`ClangChangeNamespace.cpp` is the standalone command-line frontend for `ChangeNamespaceTool`. It parses options, runs the AST matcher tool over compile-command-backed sources, applies formatting, and writes changed source either to stdout, YAML, or files.

## Important APIs/data structures

- Command-line options include `--old_namespace`, `--new_namespace`, `--file_pattern`, `-i`, `--dump_result`, `--style`, and `--allowed_file`.
- `GetAllowedSymbolPatterns()` reads newline-separated regexes used to suppress symbol-reference rewrites.
- `tooling::CommonOptionsParser` and `tooling::RefactoringTool` drive compilation database handling and AST traversal.
- `change_namespace::ChangeNamespaceTool` supplies matchers and writes replacements.
- `formatAndApplyAllReplacements()` applies replacements to a `Rewriter`.
- YAML output uses `llvm::yaml::escape()` for rewritten source text.

## Control flow

`main()` installs crash stack tracing, parses common options, creates a refactoring tool over the input files, loads optional allowed-symbol patterns, registers namespace-change matchers, and runs the frontend action. After traversal, it creates diagnostics, source manager, and rewriter objects, applies all replacements with the selected style, and then either overwrites files, emits a YAML array of changed file contents, or prints each changed file with delimiters.

## Dependencies

The file depends on `ChangeNamespace.h`, Clang AST matchers, frontend actions, diagnostics, rewriting, common options parsing, refactoring/tooling infrastructure, LLVM command-line parsing, signals, memory buffers, and YAML escaping.

## Integration points

This tool is the user-facing executable built by `tool/CMakeLists.txt`. It passes `RefactoringTool::getReplacements()` into `ChangeNamespaceTool`, then consumes the same replacement map to determine changed files and produce output.

## Risks

The allowed file is treated as regex text after trimming nonempty lines; invalid or overly broad regexes can suppress needed edits. Output modes are mutually implicit rather than exclusive. Applying replacements can fail if edits conflict or refer to unavailable files. YAML mode assumes changed files can be resolved by the tool file manager.

## Test/build signals

Build signals include successful linking against the change-namespace library and Clang tooling libraries. Runtime tests should cover required option validation, missing allowed-file handling, stdout/YAML/in-place output, formatting style selection, and correct changed-file enumeration.
