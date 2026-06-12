# Research: sources/llvm-project/lldb/source/Plugins/DynamicLoader/POSIX-DYLD/CMakeLists.txt

## Purpose
This build file defines LLDB's POSIX DYLD dynamic-loader plugin target.

## Important APIs/data structures
It calls `add_lldb_library(lldbPluginDynamicLoaderPosixDYLD PLUGIN ...)` with `DYLDRendezvous.cpp` and `DynamicLoaderPOSIXDYLD.cpp` as sources.

## Control flow
There is no runtime control flow in this file. CMake creates the plugin target, compiles the POSIX rendezvous reader and dynamic-loader implementation, and links the required LLVM/LLDB components.

## Dependencies
The target links LLVM `Support` and LLDB libraries `lldbBreakpoint`, `lldbCore`, `lldbHost`, `lldbSymbol`, `lldbTarget`, `lldbPluginProcessElfCore`, and `lldbPluginProcessUtility`.

## Integration points
The target integrates the POSIX dynamic-loader plugin into LLDB's plugin build. Its dependencies indicate integration with ELF core/process support, breakpoint handling, target images, and symbol/module management.

## Risks
This file does not show implementation details, so risks visible here are build-graph risks: missing process/ELF dependencies would break linking, and changes in the source files' library usage must be reflected here.

## Test/build signals
Primary signals are successful CMake configuration, compilation, and linking of `lldbPluginDynamicLoaderPosixDYLD`. Runtime plugin registration and POSIX target shared-library load/unload behavior are downstream signals from the source files named here.
