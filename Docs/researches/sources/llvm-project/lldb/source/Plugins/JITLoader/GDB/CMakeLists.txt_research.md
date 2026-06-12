# Research: sources/llvm-project/lldb/source/Plugins/JITLoader/GDB/CMakeLists.txt

## Purpose
This CMake file defines the LLDB GDB-interface JIT loader plugin. It generates plugin property headers from TableGen, builds `JITLoaderGDB.cpp`, links required LLDB libraries, and wires generated-property dependencies into the target.

## Important APIs and Data Structures
The file calls `lldb_tablegen` three times to produce `JITLoaderGDBProperties.inc`, `JITLoaderGDBPropertiesEnum.inc`, and `JITLoaderGDBProperties.json` from `JITLoaderGDBProperties.td`. It then uses `add_lldb_library(lldbPluginJITLoaderGDB PLUGIN ...)` to build the plugin. `add_dependencies` ensures generated property headers exist before the plugin compiles.

## Control flow
CMake first schedules property generation, then defines the plugin library from `JITLoaderGDB.cpp`, links LLVM Support and LLDB libraries, and finally attaches explicit dependencies on the generated `.inc` targets.

## Dependencies
The plugin links against `lldbBreakpoint`, `lldbCore`, `lldbInterpreter`, `lldbSymbol`, `lldbTarget`, `lldbUtility`, and `lldbPluginObjectFileMachO`. The Mach-O dependency is needed for special JIT object load address handling in the implementation.

## Integration points
Generated property files are included by `JITLoaderGDB.cpp` to define the `plugin.jit-loader.gdb.enable` setting. The plugin target integrates with LLDB's JITLoader plugin kind inherited from the parent directory.

## Risks
The generated include files are compile-time dependencies; removing the `add_dependencies` entries could cause parallel build races. The Mach-O plugin dependency must remain tolerated by parent directory policy. Property schema changes require regenerating all three generated outputs.

## Test/Build Signals
Build signals include successful TableGen generation and linking of `lldbPluginJITLoaderGDB`. Runtime signals include setting availability for `plugin.jit-loader.gdb.enable` and correct plugin creation based on that setting.
