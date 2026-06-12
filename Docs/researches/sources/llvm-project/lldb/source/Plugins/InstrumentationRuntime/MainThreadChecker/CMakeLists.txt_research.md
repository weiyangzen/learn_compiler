# Research: sources/llvm-project/lldb/source/Plugins/InstrumentationRuntime/MainThreadChecker/CMakeLists.txt

## Purpose
This CMake file defines the LLDB MainThreadChecker instrumentation runtime plugin target.

## Important APIs/data structures
It declares `lldbPluginInstrumentationRuntimeMainThreadChecker` as a plugin library built from `InstrumentationRuntimeMainThreadChecker.cpp`.

## Control flow
CMake builds the plugin as part of the instrumentation runtime subtree. The compiled implementation registers the MainThreadChecker runtime with LLDB.

## Dependencies
The target links LLVM `Support` and LLDB libraries for breakpoints, core, expression, interpreter, symbols, and targets.

## Integration points
The target corresponds to the MainThreadChecker plugin implementation, which uses breakpoint and target APIs and returns extended stop info/backtraces.

## Risks
The listed dependencies include expression/interpreter libraries even though the current source mostly uses target, symbol, breakpoint, and structured data APIs; dependency drift should be monitored as implementation changes.

## Test/build signals
Successful build of `lldbPluginInstrumentationRuntimeMainThreadChecker` validates this file. Runtime tests should verify report breakpoint setup and stop-info backtrace reconstruction.
