# Research: sources/llvm-project/lldb/source/Plugins/ABI/CMakeLists.txt

## Purpose
Defines the top-level LLDB ABI plugin build policy and conditionally includes architecture-specific ABI plugin directories.

## Important APIs/data structures
The file sets directory properties `LLDB_PLUGIN_KIND` to `ABI` and `LLDB_TOLERATED_PLUGIN_DEPENDENCIES` to `ProcessUtility` and `TypeSystem`. It loops over target names `AArch64 ARM ARC Hexagon LoongArch Mips MSP430 PowerPC RISCV SystemZ X86`.

## Control flow
For each listed architecture, CMake checks whether the target is present in `LLVM_TARGETS_TO_BUILD`. If so, it calls `add_subdirectory(${target})`, allowing that architecture's ABI plugin target to be defined.

## Dependencies
This file depends on LLVM's configured target list and LLDB's plugin CMake infrastructure. It does not compile sources directly, but its tolerated dependency policy affects subdirectories.

## Integration points
All ABI plugin directories in this subset are reached through this file. It is the build gate that determines whether AArch64, ARC, ARM, Hexagon, LoongArch, MSP430, and Mips ABI plugin definitions participate in the configured build.

## Risks
If an architecture name differs from `LLVM_TARGETS_TO_BUILD`, its ABI plugin directory will not be added. New ABI plugin directories require this loop to be updated. Tolerated dependency policy changes can expose plugin layering violations in subtargets.

## Test/build signals
Configure-time output and generated build files should show only enabled-target ABI subdirectories. Enabling a listed target should create the corresponding `lldbPluginABI...` target; disabling it should omit that plugin.
