# Research: sources/llvm-project/lldb/tools/intel-features/cli-wrapper.cpp

## Purpose

`cli-wrapper.cpp` is the aggregate LLDB plugin initializer for Intel feature commands.

## Important APIs and Data Structures

- Exports `lldb::PluginInitialize(lldb::SBDebugger debugger)`.
- Conditionally includes `intel-mpx/cli-wrapper-mpxtable.h` and calls `MPXPluginInitialize` when `BUILD_INTEL_MPX` is defined.

## Control Flow

LLDB loads the shared library and invokes `PluginInitialize`; the wrapper then delegates command registration to each compiled-in feature initializer and returns true.

## Dependencies

Depends on `lldb/API/SBDebugger.h` and feature-specific headers selected by CMake compile definitions.

## Integration Points

Integrates optional feature libraries into one plugin library named `lldbIntelFeatures`.

## Risks

Feature registration errors are not checked; `MPXPluginInitialize` return value is ignored. Adding features requires coordinated CMake defines, includes, and calls.

## Test and Build Signals

Build signals include compilation with expected `BUILD_*` defines. Runtime signals include successful `plugin load` and visible registered commands such as `mpx-table`.
