# Research: sources/llvm-project/lldb/source/Plugins/Highlighter/CMakeLists.txt

## Purpose
This CMake file wires LLDB's highlighter plugin subdirectories into the build. It conditionally includes Tree-sitter highlighters and always includes Clang and Default highlighters.

## Important APIs/data structures
The important CMake commands are `if (LLDB_ENABLE_TREESITTER)`, `add_subdirectory(TreeSitter)`, `add_subdirectory(Clang)`, and `add_subdirectory(Default)`. The controlling variable is `LLDB_ENABLE_TREESITTER`.

## Control flow
During CMake configuration, Tree-sitter support is added only when `LLDB_ENABLE_TREESITTER` is true. Clang and Default highlighter directories are always processed afterward.

## Dependencies
This file depends on the surrounding LLDB CMake environment defining `LLDB_ENABLE_TREESITTER` and the three subdirectories containing their own build rules.

## Integration points
It is the top-level integration point for highlighter plugins under `source/Plugins/Highlighter`. It determines whether the generic Tree-sitter library and Rust/Swift Tree-sitter plugins enter the build.

## Risks
If Tree-sitter dependencies are unavailable but `LLDB_ENABLE_TREESITTER` is set, configuration failures will occur in the nested Tree-sitter files. Clang and Default highlighters are unconditional, so their build dependencies must always be satisfied.

## Test/build signals
Build checks should configure LLDB with `LLDB_ENABLE_TREESITTER` both enabled and disabled. The disabled case should still build Clang and Default highlighter plugins, while the enabled case should also descend into Tree-sitter.
