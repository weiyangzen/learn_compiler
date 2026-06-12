# Research: sources/llvm-project/lldb/source/Plugins/Disassembler/CMakeLists.txt

## Purpose
Defines the Disassembler plugin group and includes the LLVM MC disassembler plugin subdirectory.

## Important APIs and Data Structures
Uses `set_property(DIRECTORY PROPERTY LLDB_PLUGIN_KIND Disassembler)` and `add_subdirectory(LLVMC)`.

## Control flow
During CMake configuration, the directory property marks child targets as Disassembler plugins, then CMake descends into `LLVMC` to define the concrete plugin target.

## Dependencies
Depends on LLDB CMake plugin infrastructure and the `LLVMC/CMakeLists.txt` child file. No direct libraries are linked here.

## Integration points
Reached from the top-level Plugins CMake file. It controls inclusion of the LLVM MC-backed disassembler in the LLDB plugin set.

## Risks
If `LLVMC` is not added here, LLDB loses its main LLVM MC disassembler plugin. Additional disassembler plugins would need explicit subdirectories and compatible plugin-kind metadata.

## Test/Build Signals
CMake should configure `lldbPluginDisassemblerLLVMC`. Runtime plugin enumeration should include the `llvm-mc` disassembler when built.
