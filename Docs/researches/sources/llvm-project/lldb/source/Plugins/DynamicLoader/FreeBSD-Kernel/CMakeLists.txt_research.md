# Research: sources/llvm-project/lldb/source/Plugins/DynamicLoader/FreeBSD-Kernel/CMakeLists.txt

## Purpose
This build file defines the LLDB plugin library for the FreeBSD kernel dynamic loader.

## Important APIs/data structures
It calls `add_lldb_library(lldbPluginDynamicLoaderFreeBSDKernel PLUGIN ...)` and compiles `DynamicLoaderFreeBSDKernel.cpp` as the plugin implementation.

## Control flow
There is no runtime control flow. The build-system flow registers a plugin library target, adds the implementation source, and links it against the LLDB libraries needed for breakpoint handling, core module management, host services, interpreter integration, symbol loading, target/process APIs, utility APIs, and ELF object parsing.

## Dependencies
The declared link libraries are `lldbBreakpoint`, `lldbCore`, `lldbHost`, `lldbInterpreter`, `lldbSymbol`, `lldbTarget`, `lldbUtility`, and `lldbPluginObjectFileELF`.

## Integration points
The target integrates the FreeBSD kernel dynamic-loader plugin into LLDB's plugin build. The explicit `lldbPluginObjectFileELF` dependency matches the implementation's ELF header checks and in-memory ELF module loading.

## Risks
Missing or stale link dependencies will surface as unresolved symbols when the plugin implementation calls LLDB target, module, breakpoint, or ELF object APIs. Over-linking can hide dependency drift, but this target is small and focused.

## Test/build signals
Primary signals are successful CMake configuration and successful compilation/linking of `lldbPluginDynamicLoaderFreeBSDKernel`. Runtime plugin discovery should expose the `freebsd-kernel` dynamic-loader plugin when LLDB initializes plugins.
