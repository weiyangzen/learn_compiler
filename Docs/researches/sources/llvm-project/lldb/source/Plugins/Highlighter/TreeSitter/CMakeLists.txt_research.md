# Research: sources/llvm-project/lldb/source/Plugins/Highlighter/TreeSitter/CMakeLists.txt

## Purpose
This CMake file builds the shared Tree-sitter highlighter support library and defines a helper function for adding generated grammar libraries. It then adds Rust and Swift Tree-sitter highlighter subdirectories.

## Important APIs/data structures
It defines `lldbTreeSitter` from `TreeSitterHighlighter.cpp`, linked with LLVM Support, LLDB Core/Utility, and `${TreeSitter_LIBRARY}`. The CMake function `add_tree_sitter_grammar(name source_dir binary_dir)` generates `parser.c` with `${TreeSitter_BINARY} generate`, builds a grammar target from generated `parser.c` and source `scanner.c`, sets C standard 11, suppresses warnings, adds generated include paths, reads `highlights.scm`, and configures `HighlightQuery.h` from `HighlightQuery.h.in`.

## Control flow
CMake first creates the common support library. Each language subdirectory can call `add_tree_sitter_grammar`, which schedules parser generation based on `grammar.js`, then declares the grammar library and generated highlight-query header. Finally, this file adds the Rust and Swift subdirectories.

## Dependencies
The file depends on LLDB CMake helpers, `${TreeSitter_LIBRARY}`, `${TreeSitter_BINARY}`, each grammar's `grammar.js`, `scanner.c`, and `highlights.scm`, and a `HighlightQuery.h.in` template in the Tree-sitter source directory.

## Integration points
Language plugins link against `lldbTreeSitter` and their generated grammar library. Generated `HighlightQuery.h` is included by each language wrapper to return the query string used by `TreeSitterHighlighter`.

## Risks
Parser generation depends on an external Tree-sitter CLI at configure/build time. Warning suppression for grammar C targets can hide generated-code or scanner portability issues. `file(READ ... highlights.scm)` makes missing highlight queries a configure-time failure.

## Test/build signals
Build validation requires Tree-sitter enabled, parser generation for Rust and Swift, successful compilation of generated parsers and scanners as C11, and successful creation of `HighlightQuery.h` for both grammars.
