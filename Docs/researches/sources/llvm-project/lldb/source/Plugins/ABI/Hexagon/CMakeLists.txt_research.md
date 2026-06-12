# Research: sources/llvm-project/lldb/source/Plugins/ABI/Hexagon/CMakeLists.txt

## Purpose
Defines the LLDB Hexagon ABI plugin target.

## Important APIs/data structures
The file calls `add_lldb_library(lldbPluginABIHexagon PLUGIN ...)` with `ABISysV_hexagon.cpp` as the source. It links LLVM `Support` and `TargetParser`, plus LLDB `lldbCore`, `lldbSymbol`, `lldbTarget`, and `lldbValueObject`.

## Control flow
When the parent ABI CMake file includes `Hexagon`, this CMake target compiles the SysV Hexagon ABI implementation into a plugin library.

## Dependencies
The target needs LLVM support/triple facilities and LLDB core, symbol, target, and value-object libraries. It does not list `lldbPluginProcessUtility`, unlike some other `RegInfoBasedABI` plugin targets in this subset.

## Integration points
The parent ABI build reaches this file only when `Hexagon` is enabled in `LLVM_TARGETS_TO_BUILD`. Runtime registration is handled by `ABISysV_hexagon::Initialize`.

## Risks
Future Hexagon ABI source splits must be reflected here. Missing value-object linkage would affect the LLVM-IR return-value path.

## Test/build signals
Successful builds create `lldbPluginABIHexagon`. Configure with Hexagon enabled to confirm this subdirectory and target are generated.
