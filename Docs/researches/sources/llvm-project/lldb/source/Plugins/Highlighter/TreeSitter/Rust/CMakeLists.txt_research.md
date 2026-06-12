# Research: sources/llvm-project/lldb/source/Plugins/Highlighter/TreeSitter/Rust/CMakeLists.txt

## Purpose
This CMake file defines the LLDB Rust Tree-sitter highlighter plugin and invokes the shared grammar-generation helper for the vendored Rust grammar.

## Important APIs/data structures
It creates `lldbPluginHighlighterTreeSitterRust` as a plugin from `RustTreeSitterHighlighter.cpp`, linking LLVM Support, LLDB Core/Utility, `lldbTreeSitter`, and `tree-sitter-rust`. It calls `add_tree_sitter_grammar(tree-sitter-rust ${CMAKE_CURRENT_SOURCE_DIR} ${CMAKE_CURRENT_BINARY_DIR})`.

## Control flow
CMake declares the plugin target, then generates/builds the `tree-sitter-rust` grammar target using the helper from the parent Tree-sitter CMake file.

## Dependencies
The plugin depends on the shared Tree-sitter support library, the generated Rust grammar target, LLDB libraries, and LLVM Support. The grammar helper depends on `tree-sitter-rust/grammar.js`, `scanner.c`, and `highlights.scm`.

## Integration points
The generated grammar provides the `tree_sitter_rust()` C function consumed by `RustTreeSitterHighlighter.cpp`. The plugin registers with LLDB for Rust language highlighting.

## Risks
The target name `tree-sitter-rust` must match the generated language function and wrapper expectations. Missing or incompatible Tree-sitter CLI/runtime components break the build when Tree-sitter highlighting is enabled.

## Test/build signals
Build should generate `parser.c`, compile the scanner, build `tree-sitter-rust`, and link `lldbPluginHighlighterTreeSitterRust`. Runtime tests should select Rust language highlighting and confirm the plugin factory returns an instance.
