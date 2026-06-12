# Research: sources/llvm-project/lldb/source/Plugins/RegisterTypeBuilder/CMakeLists.txt

## Purpose
Defines the Clang-backed register type builder plugin target.

## Important APIs and Data Structures
Sets `LLDB_PLUGIN_KIND` to `RegisterTypeBuilder` and adds `lldbPluginRegisterTypeBuilderClang` from `RegisterTypeBuilderClang.cpp`, linking LLVM `Support`, `lldbCore`, and `lldbTarget`.

## Control Flow
CMake classifies the directory as register-type-builder plugins and compiles the Clang implementation into a plugin library.

## Dependencies
Depends on LLDB CMake plugin helpers and target/core libraries that expose register flags and target type systems.

## Integration Points
Integrates register bitfield type construction into LLDB's plugin build graph.

## Risks
Adding dependencies in the C++ file may require updating link libraries. Incorrect plugin kind would prevent the builder from being discovered where register type builders are expected.

## Test/Build Signals
Build success of `lldbPluginRegisterTypeBuilderClang` and plugin discovery are the main signals. Tests should ask a target for a register type builder and build a flagged register type.
