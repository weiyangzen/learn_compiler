# Research: sources/llvm-project/lldb/source/Plugins/Process/FreeBSD-Kernel-Core/ProcessFreeBSDKernelCoreProperties.td

## Purpose
Defines user-configurable properties for the FreeBSD kernel core plugin.

## Important APIs/data structures
`Properties`, `Property<"auto-reload", "Boolean">`, default value `true`, and property description text.

## Control flow
LLDB TableGen consumes this file to generate property definitions, enum data, and JSON used by the plugin properties class.

## Dependencies
Depends on LLDB's `PropertiesBase.td` and the CMake tablegen targets in the same directory.

## Integration points
The generated includes are used by `ProcessFreeBSDKernelCore.cpp` to initialize plugin properties and query whether thread information should be reloaded automatically.

## Risks
Changing property names or defaults alters debugger-visible settings and command behavior.

## Test/build signals
Successful generation of `ProcessFreeBSDKernelCoreProperties.inc`, enum includes, and JSON is the build signal.
