# Research: sources/llvm-project/lldb/source/Plugins/InstrumentationRuntime/Utility/CMakeLists.txt

## Purpose
This CMake file defines a shared LLDB instrumentation-runtime utility library. The library contains reusable sanitizer report retrieval and module-selection helpers used by sanitizer runtime plugins.

## Important APIs and Data Structures
The build API is `add_lldb_library(lldbPluginInstrumentationRuntimeUtility ...)`. The source list contains `ReportRetriever.cpp` and `Utility.cpp`. The `LINK_LIBS` list declares the LLDB libraries needed by those helpers.

## Control flow
At configure time, the file creates the `lldbPluginInstrumentationRuntimeUtility` target. Unlike sanitizer runtime targets, this target is not marked `PLUGIN`; it is a support library that other plugin code can link against.

## Dependencies
The utility library links against `lldbBreakpoint`, `lldbCore`, `lldbExpression`, `lldbSymbol`, `lldbTarget`, and `lldbValueObject`. These dependencies reflect report breakpoint setup, expression evaluation, module/symbol lookup, target access, and value-object decoding.

## Integration points
The target integrates reusable instrumentation runtime support with sanitizer plugins. In this source subset, `ReportRetriever` implements ASan report retrieval while `Utility` implements Darwin ASan module preference logic.

## Risks
Because it is a shared utility target, dependency drift can affect multiple sanitizer plugins. If future helpers require additional LLDB libraries, the link list must be updated here. Keeping ASan-specific names inside a generic utility target can also make ownership less obvious.

## Test/Build Signals
Build signals are successful compilation and linking of the utility target and downstream sanitizer targets that consume it. Runtime signals are ASan-style report retrieval and correct preferred module selection on Darwin.
