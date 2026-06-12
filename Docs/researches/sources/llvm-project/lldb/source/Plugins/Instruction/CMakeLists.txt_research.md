# Research: sources/llvm-project/lldb/source/Plugins/Instruction/CMakeLists.txt

## Purpose

This CMake file is the parent build entry for LLDB instruction emulation plugins. It sets the plugin kind for the directory and adds architecture-specific instruction plugin subdirectories.

## Important APIs/data structures

- `set_property(DIRECTORY PROPERTY LLDB_PLUGIN_KIND Instruction)` marks child targets as instruction plugins in LLDB's CMake conventions.
- `add_subdirectory` includes `ARM`, `ARM64`, `LoongArch`, `MIPS`, `MIPS64`, `PPC64`, and `RISCV`.

## Control flow

When CMake processes this directory, it first sets the directory-level plugin kind. It then descends into each listed architecture directory. Each child directory is responsible for defining its own plugin library target and dependencies.

## Dependencies

The file depends on LLDB's CMake plugin infrastructure recognizing `LLDB_PLUGIN_KIND`. It also depends on each listed child directory having a valid `CMakeLists.txt`.

## Integration points

This is the integration point between the LLDB build and all architecture-specific instruction emulation plugins. The files in the work item for ARM64, LoongArch, MIPS, and MIPS64 are reached from this parent traversal.

## Risks

All listed subdirectories are added unconditionally here. Architecture-specific target gating, if needed, must happen in child files. A missing child directory or invalid child target breaks configuration from this parent. Adding a new instruction plugin requires updating this list.

## Test/build signals

The primary signal is CMake configuration success. Downstream build signals are the successful creation of each architecture plugin target. Failures in one child plugin can surface during parent traversal even when other plugins are unrelated.
