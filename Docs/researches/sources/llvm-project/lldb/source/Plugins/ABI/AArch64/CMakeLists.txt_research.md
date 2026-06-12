# Research: sources/llvm-project/lldb/source/Plugins/ABI/AArch64/CMakeLists.txt

## Purpose
Defines the LLDB AArch64 ABI plugin library and lists the AArch64 ABI implementations that participate in the build.

## Important APIs/data structures
The CMake entry uses `add_lldb_library(lldbPluginABIAArch64 PLUGIN ...)`. Sources are `ABIAArch64.cpp`, `ABIMacOSX_arm64.cpp`, and `ABISysV_arm64.cpp`. Link components are LLVM `Support` and `TargetParser`; LLDB libraries are `lldbCore`, `lldbSymbol`, `lldbTarget`, and `lldbValueObject`.

## Control flow
When the parent ABI CMake file adds the `AArch64` subdirectory, this file creates a plugin target. CMake compiles the shared AArch64 ABI base plus Apple and SysV variants into one LLDB plugin library.

## Dependencies
The target depends on LLVM support/triple parsing and LLDB core, symbol, target, and value-object facilities. It does not explicitly link `ProcessUtility`, unlike some other architecture ABI plugins in this subset.

## Integration points
The plugin target is selected by `sources/llvm-project/lldb/source/Plugins/ABI/CMakeLists.txt` only when `AArch64` is present in `LLVM_TARGETS_TO_BUILD`. Runtime plugin registration is performed by the source files included here.

## Risks
Adding a source file to the AArch64 ABI directory without updating this CMake file would omit it from the plugin. Removing `TargetParser` or value-object linkage would break code paths that inspect triples or synthesize return objects.

## Test/build signals
A configured LLVM build with `AArch64` enabled should generate `lldbPluginABIAArch64`. Compile/link failures here indicate mismatched source lists or missing dependencies for the AArch64 ABI implementation.
