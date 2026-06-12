# Research: sources/llvm-project/lldb/source/Plugins/DynamicLoader/MacOSX-DYLD/CMakeLists.txt

## Purpose
This build file defines the LLDB plugin library that implements Darwin/macOS DYLD dynamic-loader support.

## Important APIs/data structures
It creates `lldbPluginDynamicLoaderMacOSXDYLD` as a plugin library and compiles `DynamicLoaderMacOSXDYLD.cpp`, `DynamicLoaderMacOS.cpp`, and `DynamicLoaderDarwin.cpp` into that target.

## Control flow
There is no runtime control flow. The build flow groups the common Darwin loader base, the modern dyld-SPI implementation, and the legacy `dyld_all_image_infos` implementation into one plugin target.

## Dependencies
The target links LLVM `Support` and `TargetParser` components and LLDB libraries for breakpoints, core modules, expression execution, host services, symbols, targets, utilities, and the Clang type-system plugin.

## Integration points
This file integrates both Darwin user-process dynamic-loader strategies into LLDB's plugin build. The paired source files coordinate plugin registration so the modern `macos-dyld` and legacy `macosx-dyld` variants are both available and selected at runtime by `UseDYLDSPI`.

## Risks
Because both concrete implementations share one build target, missing dependencies for either implementation can break the whole plugin. Expression and Clang type-system dependencies are required for TLS function-call paths in the common Darwin base and notification argument decoding.

## Test/build signals
Primary signals are successful compilation and linking of `lldbPluginDynamicLoaderMacOSXDYLD`. Runtime signals are registration of both `macos-dyld` and `macosx-dyld`, with only one selected for a process depending on OS version, live-session status, and dyld SPI availability.
