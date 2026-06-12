# Research: sources/llvm-project/lldb/source/Plugins/Process/mach-core/CMakeLists.txt

## Purpose
Defines the LLDB `lldbPluginProcessMachCore` plugin target and its source/link dependencies.

## Important APIs/data structures
- Source files listed: `ProcessMachCore.cpp`, `ThreadMachCore.cpp`, and `RegisterContextUnifiedCore.cpp`.
- Links LLVM `Support` and LLDB libraries for breakpoints, core, host, symbol, target, utility, Darwin kernel dynamic loading, macOS DYLD loading, and Mach-O object files.

## Control flow
CMake consumes this file during LLDB build configuration to compile the Mach-O core process plugin and link it against the dynamic loader and object-file plugins it uses at runtime.

## Dependencies
Depends on LLDB CMake helper `add_lldb_library`, LLVM Support, and the listed LLDB libraries/plugins. The dynamic-loader and ObjectFileMachO dependencies match calls in `ProcessMachCore.cpp`.

## Integration points
Produces a plugin library registered by `ProcessMachCore::Initialize`. The dependency list enables Mach-O core loading, kernel/user dynamic-loader selection, and object-file thread context extraction.

## Risks
Missing a link library can compile successfully in some build modes but fail during plugin linkage or runtime symbol resolution. Adding source files without updating this target would exclude implementation from builds.

## Test/build signals
A successful LLDB build of `lldbPluginProcessMachCore` is the primary signal. Loading Mach-O core files in LLDB validates runtime linkage to dynamic loader and object-file plugins.
