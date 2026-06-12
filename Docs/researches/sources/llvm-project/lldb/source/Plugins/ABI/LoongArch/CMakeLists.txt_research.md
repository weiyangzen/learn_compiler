# Research: sources/llvm-project/lldb/source/Plugins/ABI/LoongArch/CMakeLists.txt

## Purpose
Defines the LLDB LoongArch ABI plugin target.

## Important APIs/data structures
The file calls `add_lldb_library(lldbPluginABILoongArch PLUGIN ...)` with `ABISysV_loongarch.cpp`. It links LLVM `Support` and `TargetParser`, plus LLDB `lldbCore`, `lldbSymbol`, `lldbTarget`, and `lldbPluginProcessUtility`.

## Control flow
When the parent ABI CMake file includes `LoongArch`, this target compiles the SysV LoongArch implementation into a plugin library.

## Dependencies
`TargetParser` supports LoongArch triple checks. `ProcessUtility` supports register-info-based ABI behavior and dynamic register-info augmentation. Core, symbol, and target libraries support the implementation's LLDB APIs.

## Integration points
The parent ABI build includes this subdirectory when `LoongArch` is enabled in `LLVM_TARGETS_TO_BUILD`. Runtime registration is performed by `ABISysV_loongarch::Initialize`.

## Risks
The target does not explicitly link `lldbValueObject` even though the implementation creates value objects; this may rely on transitive linkage. Future source splits need CMake updates.

## Test/build signals
Successful builds create `lldbPluginABILoongArch`. Configure with LoongArch enabled and run link checks around return-value code paths to catch missing dependencies.
