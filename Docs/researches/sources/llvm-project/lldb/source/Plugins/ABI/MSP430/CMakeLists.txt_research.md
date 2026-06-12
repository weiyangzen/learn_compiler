# Research: sources/llvm-project/lldb/source/Plugins/ABI/MSP430/CMakeLists.txt

## Purpose
Defines the LLDB MSP430 ABI plugin target.

## Important APIs/data structures
The file calls `add_lldb_library(lldbPluginABIMSP430 PLUGIN ...)` with `ABISysV_msp430.cpp`. It links LLVM `Support` and `TargetParser`, plus LLDB `lldbCore`, `lldbSymbol`, `lldbTarget`, and `lldbValueObject`.

## Control flow
When the parent ABI CMake file includes `MSP430`, this target compiles the MSP430 SysV implementation into a plugin library.

## Dependencies
LLVM target parsing supports triple checks. LLDB value-object linkage is present even though current return-value functionality is mostly stubbed, leaving room for future implementation.

## Integration points
The parent ABI build includes this directory when `MSP430` is in `LLVM_TARGETS_TO_BUILD`. Runtime registration is handled by `ABISysV_msp430::Initialize`.

## Risks
Future implementation growth may require additional link libraries. Since this plugin is minimal, build success does not imply expression-call support.

## Test/build signals
Successful builds create `lldbPluginABIMSP430`. Configure with MSP430 enabled to confirm target generation and plugin registration.
