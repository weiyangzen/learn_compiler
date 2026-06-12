# Research: sources/llvm-project/clang-tools-extra/clang-include-fixer/find-all-symbols/tool/FindAllSymbolsMain.cpp

## Purpose
This file implements the `find-all-symbols` command-line tool, including per-file YAML emission and merge mode for symbol database generation.

## Important APIs and Data Structures
It defines command-line options `-output-dir` and `-merge-dir`, `YamlReporter`, and `Merge`. It uses `CommonOptionsParser`, `ClangTool`, `FindAllSymbolsActionFactory`, `SymbolInfo::SignalMap`, `DefaultThreadPool`, `MemoryBuffer`, and YAML helpers from `SymbolInfo`.

## Control Flow
`main` parses options and requires at least one source path. With `-merge-dir`, it treats the first source path as output and merges YAML files. Otherwise it creates a reporter, builds an action factory with the STL postfix map, and runs the Clang tool. Merge mode parses files in parallel, caps each file's `Seen` and `Used` to one, accumulates signals under a mutex, and writes one YAML output.

## Dependencies
It depends on Clang tooling/frontend APIs, LLVM filesystem/threading utilities, `FindAllSymbolsAction`, `STLPostfixHeaderMap`, `SymbolInfo`, and `SymbolReporter`.

## Integration Points
The Python batch runner invokes normal mode for each file and merge mode for the final database.

## Risks
Merge silently skips unreadable files after printing an error. Heavy mutex contention is noted. `createUniqueFile` failure is not checked in `YamlReporter`.

## Test/Build Signals
Tests should cover CLI parse failures, per-TU YAML output, merge accumulation, unreadable YAML handling, and deterministic symbol identity.
