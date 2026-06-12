# Research: sources/llvm-project/clang-tools-extra/unittests/clang-include-fixer/find-all-symbols/FindAllSymbolsTests.cpp

## Purpose

This file tests the symbol discovery engine used by clang-include-fixer. It verifies which declarations and macros are reported from headers, how include paths are mapped, and whether symbols are marked as seen and used.

## Important APIs and Data Structures

- `TestSymbolReporter` implements `SymbolReporter` and accumulates a `SymbolInfo::SignalMap`.
- `FindAllSymbolsTest` provides `runFindAllSymbols`, `seen`, and `used` helpers.
- `FindAllSymbolsActionFactory` drives AST and preprocessor collection.
- `HeaderMapCollector::RegexHeaderMap` maps private/internal headers to public include names.
- `SymbolInfo` records symbol name, kind, header, and contexts such as namespace, record, and enum.
- `llvm::vfs::InMemoryFileSystem`, `FileManager`, and `tooling::ToolInvocation` create a virtual compile.

## Control Flow

`runFindAllSymbols` creates virtual headers, a source file including those headers, private-header mappings, and optional dirty-path headers. It runs `FindAllSymbolsActionFactory`, checks baseline internal symbols, then each test asserts `seen` and `used` counts for the symbols under study. Cases cover variables, `extern "C"` functions and structs, C++ records, templates and specializations, functions, namespaces, decayed array parameters, typedefs and aliases, enums and enum constants, IWYU private pragmas, macros, and friend declarations.

## Dependencies

The file includes find-all-symbols headers, AST matchers, Clang file/frontend/tooling headers, LLVM VFS and memory buffers, and GoogleTest. It depends on Clang's parser and preprocessor to produce both declaration and macro events.

## Integration Points

The reported `SymbolInfo` data is consumed by include-fixer indexes. Header mapping behavior here feeds public include selection for symbols declared in private or generated headers.

## Risks

The test suite encodes specific collection policy choices, such as ignoring forward declarations, explicit specializations, nested class symbols in some cases, anonymous enum declarations, and friend declarations. Path cleanup is platform-conditional for non-MSVC/non-MinGW builds, so platform differences are expected. Changing symbol usage heuristics can require many count updates.

## Test and Build Signals

The `FindAllSymbolsTest` GoogleTest fixture runs inside the `FindAllSymbolsTests` target. Passing tests signal stable symbol extraction, header mapping, and usage signal accounting for representative C and C++ constructs.
