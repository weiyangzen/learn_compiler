# Research: sources/llvm-project/lldb/source/Plugins/InstrumentationRuntime/TSan/CMakeLists.txt

## Purpose
This CMake file defines the LLDB ThreadSanitizer instrumentation runtime plugin target.

## Important APIs/data structures
It declares `lldbPluginInstrumentationRuntimeTSan` as a plugin target built from `InstrumentationRuntimeTSan.cpp`.

## Control flow
CMake compiles and links the TSan plugin as part of the instrumentation runtime subtree. The implementation source is outside this work item, but the target prepares it for LLDB plugin registration.

## Dependencies
The target links LLDB breakpoint, core, expression, interpreter, symbol, target, value object, and process utility libraries.

## Integration points
The dependency set suggests the TSan implementation needs richer report inspection than ASan, including expression/interpreter and value-object support in addition to breakpoints and target/symbol APIs.

## Risks
Because only the build file is in this work item, behavioral assumptions come from target naming and dependencies rather than source inspection. Dependency changes in `InstrumentationRuntimeTSan.cpp` must be reflected here to avoid link failures.

## Test/build signals
The build signal is successful compilation/linking of `lldbPluginInstrumentationRuntimeTSan`. Runtime validation should come from TSan report detection and stop-info tests in the broader LLDB suite.
