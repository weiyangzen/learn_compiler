# Research: sources/llvm-project/lldb/source/Plugins/Highlighter/Clang/CMakeLists.txt

## Purpose
This CMake file defines the LLDB Clang highlighter plugin target.

## Important APIs/data structures
It uses `add_lldb_library(lldbPluginHighlighterClang PLUGIN ...)` with `ClangHighlighter.cpp` as the source. It links the LLVM `Support` component and LLDB libraries `lldbCore` and `lldbUtility`.

## Control flow
CMake processes this file when the parent highlighter CMake file adds the `Clang` subdirectory. It creates a plugin library target and attaches link requirements.

## Dependencies
The target depends on LLDB's CMake helper macros, LLVM Support, LLDB Core, and LLDB Utility. The source itself also uses Clang lexer APIs, but those are not explicitly listed here because they may arrive through target-level dependencies elsewhere in the LLDB build.

## Integration points
The target produces the `HighlighterClang` plugin implementation that registers with LLDB's plugin manager at runtime.

## Risks
If Clang lexer/library dependencies are not transitively available, this target can fail at compile or link time. Because it is declared as a plugin, build behavior may differ across static and shared LLDB plugin configurations.

## Test/build signals
Successful configuration should include `lldbPluginHighlighterClang`. Build validation requires compiling `ClangHighlighter.cpp` and resolving its LLDB and LLVM symbols.
