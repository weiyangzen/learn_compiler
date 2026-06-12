# Research: sources/llvm-project/lldb/source/Plugins/ABI/RISCV/CMakeLists.txt

## Purpose
Defines the LLDB RISC-V ABI plugin target. The target builds the single RISC-V System V ABI implementation and links its required LLVM/LLDB dependencies.

## Important APIs/data structures
- `add_lldb_library(lldbPluginABIRISCV PLUGIN ...)` declares the plugin target.
- Source list contains `ABISysV_riscv.cpp`.
- LLVM link components are `Support` and `TargetParser`.
- LLDB link libraries are `lldbCore`, `lldbSymbol`, `lldbTarget`, `lldbPluginProcessUtility`, and `lldbValueObject`.

## Control flow
CMake configures, compiles, and links `ABISysV_riscv.cpp` into an LLDB plugin. The linked utility and value libraries provide register metadata and return-value support used by the implementation.

## Dependencies
`TargetParser` supports triple checks for RV32/RV64. `lldbPluginProcessUtility` is needed for `Utility/RISCV_DWARF_Registers.h` and related register support. `lldbCore`, `lldbSymbol`, `lldbTarget`, and `lldbValueObject` match plugin registration, unwind, target/register, and value-object usage.

## Integration points
This file is the build integration point for the `sysv-riscv` ABI plugin. It makes the implementation available to LLDB's plugin system as `lldbPluginABIRISCV`.

## Risks
Omitting `lldbPluginProcessUtility` can break register metadata linkage. New implementation dependencies must be reflected here. Since only one source file is listed, adding a separate family coordinator or helper source requires updating this target.

## Test/build signals
Primary signal is successful build of `lldbPluginABIRISCV`. Runtime checks should verify `sysv-riscv` plugin registration, RV32/RV64 target selection, and absence of unresolved process-utility register symbols.
