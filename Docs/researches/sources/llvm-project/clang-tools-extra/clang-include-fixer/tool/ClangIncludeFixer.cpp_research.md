# Research: sources/llvm-project/clang-tools-extra/clang-include-fixer/tool/ClangIncludeFixer.cpp

## Purpose
This file implements the standalone include fixer command, including database setup, symbol query mode, JSON output for editors, and source rewriting.

## Important APIs and Data Structures
Key options include `-db`, `-input`, `-query-symbol`, `-minimize-paths`, `-q`, `-stdin`, `-output-headers`, `-insert-header`, and `-style`. It defines YAML traits for `IncludeFixerContext`, `HeaderInfo`, `QuerySymbolInfo`, and `tooling::Range`. It creates `SymbolIndexManager` instances from fixed strings, YAML files/directories, or fuzzy YAML.

## Control Flow
`includeFixerMain` parses tooling options, optionally overlays stdin content, handles insert-header mode by parsing an `IncludeFixerContext`, creating include fixer replacements, applying them to stdin, and exiting. Direct query mode searches the symbol index and emits JSON. Otherwise the file is parsed through `IncludeFixerActionFactory`, optional header candidates are emitted as JSON, or replacements are built and applied to stdin or rewritten files.

## Dependencies
It depends on include-fixer core classes, symbol indexes, Clang formatting, rewriting, tooling replacements, CommonOptionsParser, LLVM YAML, memory buffers, and paths.

## Integration Points
Editor integrations call `-stdin -output-headers`, then `-stdin -insert-header=<context>`. The YAML schema is shared with `IncludeFixerContext`; symbol data comes from `find-all-symbols`.

## Risks
`SourcePathList().front()` assumes at least one source. Insert-header mode asserts nonempty headers and requires all candidate headers to be identical. Direct JSON output is hand-written and must remain parseable. File mode overwrites changed files.

## Test/Build Signals
Tests should cover all database modes, stdin overlay, query-symbol JSON, candidate output JSON, insert-header replacement formatting, quiet output, and failure paths for missing YAML DBs.
