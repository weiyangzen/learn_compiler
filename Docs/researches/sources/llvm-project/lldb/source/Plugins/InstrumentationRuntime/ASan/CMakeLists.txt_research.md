# Research: sources/llvm-project/lldb/source/Plugins/InstrumentationRuntime/ASan/CMakeLists.txt

## Purpose
This CMake file defines the LLDB AddressSanitizer instrumentation runtime plugin target.

## Important APIs/data structures
It calls `add_lldb_library(lldbPluginInstrumentationRuntimeASan PLUGIN ...)` with `InstrumentationRuntimeASan.cpp` as its source. Link libraries include breakpoint, core, symbol, target, and instrumentation runtime utility support.

## Control flow
CMake registers and builds the ASan runtime plugin as part of the instrumentation runtime plugin tree. The compiled library provides the plugin implementation that registers itself at LLDB startup or plugin initialization time.

## Dependencies
The target depends on `lldbBreakpoint`, `lldbCore`, `lldbSymbol`, `lldbTarget`, and `lldbPluginInstrumentationRuntimeUtility`.

## Integration points
The utility dependency supplies `ReportRetriever`, which the ASan implementation uses to set up report breakpoints and retrieve sanitizer report data.

## Risks
If ASan implementation starts using expression or interpreter APIs, the link list may need expansion. A missing utility dependency would break report handling linkage.

## Test/build signals
Successful build of `lldbPluginInstrumentationRuntimeASan` validates the file. Runtime tests should verify plugin registration and ASan report breakpoint creation.
