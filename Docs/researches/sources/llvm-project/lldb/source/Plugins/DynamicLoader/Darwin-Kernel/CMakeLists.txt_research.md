# Research: sources/llvm-project/lldb/source/Plugins/DynamicLoader/Darwin-Kernel/CMakeLists.txt

## Purpose
Defines the build target and generated settings files for the Darwin kernel dynamic-loader plugin.

## Important APIs and Data Structures
Uses `lldb_tablegen` to generate `DynamicLoaderDarwinKernelProperties.inc`, `DynamicLoaderDarwinKernelPropertiesEnum.inc`, and `DynamicLoaderDarwinKernelProperties.json` from `DynamicLoaderDarwinKernelProperties.td`. Uses `add_lldb_library(lldbPluginDynamicLoaderDarwinKernel PLUGIN ...)` with `DynamicLoaderDarwinKernel.cpp` and adds dependencies on the generated property targets.

## Control flow
CMake first configures tablegen targets for property definitions and enum definitions, then builds the plugin library and ensures it depends on generated headers needed by the source.

## Dependencies
Links LLDB libraries `lldbBreakpoint`, `lldbCore`, `lldbHost`, `lldbInterpreter`, `lldbSymbol`, `lldbTarget`, `lldbUtility`, and `lldbPluginObjectFileMachO`.

## Integration points
The generated property includes are included by `DynamicLoaderDarwinKernel.cpp`. The target provides the plugin registered as `DynamicLoaderDarwinKernel` and integrates with Mach-O object-file support.

## Risks
Generated property headers are required at compile time; missing tablegen dependencies can cause include-order races. Mach-O object support is essential because the plugin reads kernel and kext images from memory.

## Test/Build Signals
Successful generation of the `.inc` files and build of `lldbPluginDynamicLoaderDarwinKernel` are the main signals. Runtime settings should expose the Darwin-kernel dynamic-loader properties.
