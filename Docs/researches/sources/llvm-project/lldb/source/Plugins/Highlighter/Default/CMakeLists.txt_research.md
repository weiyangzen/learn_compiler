# Research: sources/llvm-project/lldb/source/Plugins/Highlighter/Default/CMakeLists.txt

## Purpose
This CMake file defines LLDB's default highlighter plugin target.

## Important APIs/data structures
It uses `add_lldb_library(lldbPluginHighlighterDefault PLUGIN ...)` with `DefaultHighlighter.cpp` as the source. It links LLVM `Support` and LLDB libraries `lldbCore` and `lldbUtility`.

## Control flow
The file is processed when the parent highlighter build adds the `Default` subdirectory. It declares the plugin library and link dependencies.

## Dependencies
It depends on LLDB's CMake helper macros, LLVM Support, and LLDB Core/Utility targets.

## Integration points
The target builds the fallback highlighter that registers as `"Default Highlighter"` and provides cursor-only highlighting.

## Risks
The target is unconditional from the parent highlighter build, so any breakage here affects all LLDB builds with highlighters. Its minimal dependencies reduce link risk.

## Test/build signals
Successful build should produce `lldbPluginHighlighterDefault`. Runtime plugin tests should verify registration and fallback selection.
