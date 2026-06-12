# Research: sources/llvm-project/lldb/unittests/Highlighter/CMakeLists.txt

## Purpose
This CMake file defines LLDB's `HighlighterTests` target and conditionally links Tree-sitter highlighter plugins.

## Important APIs/Data Structures
When `LLDB_ENABLE_TREESITTER` is true, `TREESITTER_HIGHLIGHTER_PLUGINS` contains Rust and Swift Tree-sitter highlighter plugin libraries. `add_lldb_unittest(HighlighterTests HighlighterTest.cpp ...)` links default, Clang, C++, Objective-C, Objective-C++, and optional Tree-sitter highlighter/language plugins.

## Control Flow
CMake conditionally sets the Tree-sitter plugin list, then declares the test executable with a fixed source file and link libraries. The source file also guards Swift/Rust tests with `LLDB_ENABLE_TREESITTER`.

## Dependencies
The target links `lldbPluginHighlighterDefault`, `lldbPluginHighlighterClang`, C++/ObjC/ObjC++ language plugins, and optional Tree-sitter Rust/Swift highlighter plugins.

## Integration Points
This file ensures highlighter selection and token-coloring tests run with the same plugins that production `HighlighterManager` discovers through LLDB's plugin system.

## Risks
Plugin linkage and compile-time source guards must stay aligned. Enabling Tree-sitter without the corresponding plugin libraries would break the target, while disabling it removes Swift/Rust highlighting coverage.

## Test/Build Signals
Successful build shows highlighter plugin dependencies resolve. Runtime tests then signal whether default, Clang, and optional Tree-sitter highlighters register and render expected token styles.
