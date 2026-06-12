# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/ModulesTests.cpp

## Purpose
This file contains focused regression tests for clangd behavior with Clang modules and C++20 module preambles. It checks that module-related preamble/index/AST paths do not crash and that visibility/macros are assigned to the right source files.

## Important APIs/Data Structures
- `TestTU` drives source, extra clang flags, virtual additional files, and AST/index construction.
- `OverlayRealFileSystemForModules` enables real filesystem overlay behavior required for modules.
- Module-map files are supplied through `AdditionalFiles`.
- `ParsedAST::getDiagnostics()`, `SourceManager`, `Preprocessor::getMacroInfo()`, `FileID`, and preamble/main `FileID`s are inspected.

## Control Flow
`TextualIncludeInPreamble` builds an index for a TU using a textual header in a module map and expects no crash. `PreambleBuildVisibility` builds with strict/local module visibility and expects no diagnostics for a typedef loaded from a module header. `Diagnostic` and `UnknownFormat` intentionally exercise problematic module builds but only assert non-crashing behavior. `ModulePreamble` builds a C++20 module unit with `--precompile` and verifies that macros before `export module` belong to the preamble file while later macros belong to the main file.

## Dependencies
The test depends on `TestFS.h`, `TestTU.h`, LLVM string utilities, gtest/gmock, and Clang module/preamble behavior exposed through `TestTU`.

## Integration Points
These tests protect clangd's AST and indexing integration with Clang modules, module maps, implicit modules, and C++20 module-unit preamble splitting.

## Risks
- Several tests assert only "does not crash", so they may not catch subtle semantic regressions.
- Module behavior often requires real filesystem interactions and is sensitive to compiler flags.
- `ModulePreamble` depends on exact preamble boundary handling for C++20 module units.

## Test/Build Signals
Passing tests indicate clangd can tolerate common and error-prone module configurations and maintains correct macro source ownership around module preamble boundaries.
