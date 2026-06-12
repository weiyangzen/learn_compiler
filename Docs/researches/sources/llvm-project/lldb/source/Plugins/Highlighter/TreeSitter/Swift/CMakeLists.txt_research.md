# Research: sources/llvm-project/lldb/source/Plugins/Highlighter/TreeSitter/Swift/CMakeLists.txt

## Purpose
This CMake file defines the LLDB Swift Tree-sitter highlighter plugin and invokes grammar generation for the vendored Swift grammar.

## Important APIs/data structures
It creates `lldbPluginHighlighterTreeSitterSwift` as a plugin from `SwiftTreeSitterHighlighter.cpp`, linking LLVM Support, LLDB Core/Utility, `lldbTreeSitter`, and `tree-sitter-swift`. It calls `add_tree_sitter_grammar(tree-sitter-swift ${CMAKE_CURRENT_SOURCE_DIR} ${CMAKE_CURRENT_BINARY_DIR})`.

## Control flow
CMake declares the Swift plugin target, then uses the parent helper to generate/build the `tree-sitter-swift` parser/scanner target and highlight query header.

## Dependencies
The plugin depends on the shared Tree-sitter support library, generated Swift grammar target, LLDB libraries, and LLVM Support. The grammar helper depends on `tree-sitter-swift/grammar.js`, `scanner.c`, and `highlights.scm`.

## Integration points
The generated grammar exports `tree_sitter_swift()`, which the Swift wrapper returns to `TreeSitterHighlighter`. The plugin registers for Swift language highlighting in LLDB.

## Risks
Tree-sitter CLI/runtime availability is required when Tree-sitter highlighters are enabled. Target names and generated function names must stay consistent with the wrapper source.

## Test/build signals
Build should generate Swift `parser.c`, compile the scanner, build `tree-sitter-swift`, and link `lldbPluginHighlighterTreeSitterSwift`. Runtime tests should select the Swift language and receive a Swift Tree-sitter highlighter instance.
