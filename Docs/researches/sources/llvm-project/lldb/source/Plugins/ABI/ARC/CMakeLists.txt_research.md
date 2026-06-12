# Research: sources/llvm-project/lldb/source/Plugins/ABI/ARC/CMakeLists.txt

## Purpose
Defines the LLDB ARC ABI plugin build target.

## Important APIs/data structures
The file calls `add_lldb_library(lldbPluginABIARC PLUGIN ...)` with `ABISysV_arc.cpp` as the only source. It links LLVM `Support` and `TargetParser`, and LLDB libraries `lldbCore`, `lldbSymbol`, `lldbTarget`, `lldbPluginProcessUtility`, and `lldbValueObject`.

## Control flow
When the parent ABI CMake file includes the `ARC` subdirectory, this target compiles the ARC SysV implementation into a plugin library. There is no separate ARC ABI aggregator source in this listed subset.

## Dependencies
`TargetParser` supports triple checks in `CreateInstance`; `ProcessUtility` supports register/process utility integration through `RegInfoBasedABI`; `lldbValueObject` is needed for synthesized return values.

## Integration points
The parent ABI build file adds this subdirectory only when `ARC` appears in `LLVM_TARGETS_TO_BUILD`. Runtime registration is performed by `ABISysV_arc::Initialize`.

## Risks
Because the plugin has a single source file, any future ARC ABI split must update this list. Missing `ProcessUtility` or value-object linkage would surface as link failures in expression-call or return-value code.

## Test/build signals
Successful builds create `lldbPluginABIARC`. A useful build signal is configuring LLVM with ARC enabled and confirming the plugin links with `ABISysV_arc.cpp`.
