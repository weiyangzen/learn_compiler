# Research: sources/llvm-project/lldb/source/Plugins/InstrumentationRuntime/BoundsSafety/CMakeLists.txt

## Purpose
This CMake file defines the BoundsSafety instrumentation runtime plugin target for LLDB.

## Important APIs/data structures
It declares `lldbPluginInstrumentationRuntimeBoundsSafety` as a plugin target using `InstrumentationRuntimeBoundsSafety.cpp`.

## Control flow
CMake builds the BoundsSafety runtime plugin as part of the instrumentation runtime subtree. The compiled plugin registers BoundsSafety runtime support with LLDB.

## Dependencies
The target links LLDB breakpoint, core, symbol, target, and instrumentation runtime utility libraries. It also links the Clang CodeGen library through `CLANG_LIBS clangCodeGen`.

## Integration points
The Clang CodeGen dependency supports demangling trap reasons emitted by clang. LLDB dependencies support breakpoints, symbols, targets, and instrumentation stop handling.

## Risks
The plugin reaches into Clang CodeGen for trap reason demangling, so Clang API changes can affect the LLDB plugin. Missing Clang linkage would surface as link failures.

## Test/build signals
Successful build of `lldbPluginInstrumentationRuntimeBoundsSafety` validates the target. Runtime tests should exercise soft trap breakpoint setup and stop-info generation.
