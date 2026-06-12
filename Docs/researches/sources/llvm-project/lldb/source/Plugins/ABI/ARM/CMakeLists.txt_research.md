# Research: sources/llvm-project/lldb/source/Plugins/ABI/ARM/CMakeLists.txt

## Purpose
Defines the LLDB ARM ABI plugin library containing both the plugin aggregator and concrete Apple/SysV 32-bit ARM ABI implementations.

## Important APIs/data structures
The file calls `add_lldb_library(lldbPluginABIARM PLUGIN ...)` with `ABIARM.cpp`, `ABIMacOSX_arm.cpp`, and `ABISysV_arm.cpp`. It links LLVM `Support` and `TargetParser`, plus LLDB `lldbCore`, `lldbSymbol`, `lldbTarget`, `lldbPluginProcessUtility`, and `lldbValueObject`.

## Control flow
When the parent ABI CMake file includes the `ARM` subdirectory, this target compiles one plugin library. The aggregator source handles runtime initialization of both concrete ABI variants.

## Dependencies
`TargetParser` supports triple/vendor decisions; `ProcessUtility` supports register-info-based ABI integration; `lldbValueObject` supports return-value synthesis. Core, symbol, and target libraries cover the common LLDB APIs used by both implementations.

## Integration points
The parent ABI build includes this directory only when `ARM` is enabled in `LLVM_TARGETS_TO_BUILD`. Runtime plugin names registered from this library include `SysV-arm` and `macosx-arm`.

## Risks
Omitting either concrete source would silently remove that ABI variant from the plugin. Link dependencies need to cover both Apple and SysV code paths, including value-object and process utility usage.

## Test/build signals
Successful builds produce `lldbPluginABIARM`. A useful configuration test enables ARM and confirms both concrete ABI factories register during plugin initialization.
