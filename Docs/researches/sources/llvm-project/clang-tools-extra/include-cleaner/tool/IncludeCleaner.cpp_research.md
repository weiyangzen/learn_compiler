# Research: sources/llvm-project/clang-tools-extra/include-cleaner/tool/IncludeCleaner.cpp

## Purpose
Implements the standalone `clang-include-cleaner` CLI that analyzes source files and prints or applies include insertions/removals.

## Important APIs/data structures
Defines command-line options (`-html`, `--only-headers`, `--ignore-headers`, `-print`, `-edit`, insert/remove flags), `Action`, `ActionFactory`, `matchesAny`, `headerFilter`, `mapInputsToAbsPaths`, and `main`.

## Control flow
`main` parses options, validates single-file-only flags, maps compile database paths to writable absolute paths, creates a `ClangTool`, builds a header filter, runs an `ActionFactory`, and writes edited files if `-edit` is set. `Action` disables irrelevant diagnostics/modules checks, records AST/PP/pragma data, runs `analyze`, applies insert/remove toggles, formats fixes, prints changes/final code, stores edits, and optionally writes HTML.

## Dependencies
Depends on public include-cleaner APIs, `AnalysisInternal.h`, clang frontend/tooling/preprocessor/format APIs, LLVM command-line/regex/signals/output utilities, and the `clangIncludeCleaner` library.

## Integration points
This is the end-to-end integration layer from compilation database and clang frontend execution to include-cleaner analysis, reporting, printing, and file editing.

## Risks
Path remapping for relative compile database entries is subtle. Regex filters are anchored at suffixes. The tool expects compilable source code and skips uncompilable files. Deprecated flags still need warning compatibility.

## Test/build signals
Covered by `tool.cpp`, `tool-ignores-warnings.cpp`, `module.cpp`, and `html.cpp` lit tests; build success verifies library/tool linkage.
