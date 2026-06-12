# Research: sources/llvm-project/lldb/source/Plugins/Architecture/CMakeLists.txt

## Purpose
Defines the Architecture plugin group and enumerates architecture plugin subdirectories.

## Important APIs and Data Structures
Uses `set_property(DIRECTORY PROPERTY LLDB_PLUGIN_KIND Architecture)` and `add_subdirectory` for `Arm`, `Mips`, `PPC64`, and `AArch64`.

## Control flow
During configuration, the directory property labels child plugin targets as Architecture plugins. CMake then descends into each listed architecture subdirectory to create concrete plugin libraries.

## Dependencies
Depends on the LLDB CMake plugin infrastructure and the child CMake files in the listed subdirectories. No direct libraries are linked here.

## Integration points
This file is reached from `source/Plugins/CMakeLists.txt`. It controls which architecture plugins are built and therefore which architecture-specific algorithms can be registered at runtime.

## Risks
Omitting a subdirectory disables that architecture plugin entirely. Adding a new architecture plugin requires adding its subdirectory here and ensuring the child target follows LLDB plugin conventions.

## Test/Build Signals
CMake configuration should show all four child plugin targets. Runtime plugin definitions should include Arm, Mips, PPC64, and AArch64 architecture plugins when built.
