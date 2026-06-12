# Research: sources/llvm-project/lldb/source/Plugins/InstrumentationRuntime/ASanLibsanitizers/CMakeLists.txt

## Purpose
This CMake file defines the LLDB instrumentation runtime plugin for ASan support provided by Apple's libsystem sanitizers runtime.

## Important APIs/data structures
It declares `lldbPluginInstrumentationRuntimeASanLibsanitizers` as a plugin target and compiles `InstrumentationRuntimeASanLibsanitizers.cpp`.

## Control flow
The target is configured and built as part of the instrumentation runtime plugin subtree. The resulting plugin registers the Libsanitizers-ASan runtime type at LLDB plugin initialization.

## Dependencies
It links `lldbBreakpoint`, `lldbCore`, `lldbSymbol`, `lldbTarget`, and `lldbPluginInstrumentationRuntimeUtility`.

## Integration points
The linked utility library supplies shared sanitizer report retrieval and breakpoint setup logic used by the plugin implementation.

## Risks
The dependency list is minimal and must track implementation includes. The plugin is platform-specific in practice because the implementation searches for a Darwin library name.

## Test/build signals
Successful build of `lldbPluginInstrumentationRuntimeASanLibsanitizers` is the build signal. Runtime tests should cover module matching for `libsystem_sanitizers.dylib`.
