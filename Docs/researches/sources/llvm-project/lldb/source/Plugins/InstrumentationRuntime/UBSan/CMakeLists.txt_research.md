# Research: sources/llvm-project/lldb/source/Plugins/InstrumentationRuntime/UBSan/CMakeLists.txt

## Purpose
This CMake file defines the LLDB UndefinedBehaviorSanitizer instrumentation runtime plugin library. It tells the LLDB build system which source file belongs to the plugin and which LLDB libraries it must link against.

## Important APIs and Data Structures
The main build API is `add_lldb_library(lldbPluginInstrumentationRuntimeUBSan PLUGIN ...)`. It lists `InstrumentationRuntimeUBSan.cpp` as the only source. `LINK_COMPONENTS Support` requests LLVM Support, while `LINK_LIBS` names LLDB component libraries needed by the implementation.

## Control flow
During CMake configuration, this file contributes a plugin target named `lldbPluginInstrumentationRuntimeUBSan`. The target is compiled from the UBSan implementation and linked with breakpoint, core, expression, interpreter, symbol, target, and value object support.

## Dependencies
The target depends on `lldbBreakpoint`, `lldbCore`, `lldbExpression`, `lldbInterpreter`, `lldbSymbol`, `lldbTarget`, and `lldbValueObject`. Those dependencies correspond to the implementation's runtime breakpoint setup, expression evaluation, stop-info creation, symbol/module access, and target process interaction.

## Integration points
The generated library integrates with the broader LLDB plugin build. Marking it `PLUGIN` makes it part of LLDB's plugin registration and loading model rather than a plain helper library.

## Risks
The dependency list must stay synchronized with includes and symbol usage in `InstrumentationRuntimeUBSan.cpp`. Missing dependencies may appear only at link time, while excessive dependencies increase build coupling. The file has no tablegen or generated-header steps, so any future plugin properties would need explicit additions.

## Test/Build Signals
The direct build signal is successful generation and linking of `lldbPluginInstrumentationRuntimeUBSan`. Runtime tests should verify that the plugin is present, registers with `PluginManager`, and handles UBSan report stops in an LLDB session.
