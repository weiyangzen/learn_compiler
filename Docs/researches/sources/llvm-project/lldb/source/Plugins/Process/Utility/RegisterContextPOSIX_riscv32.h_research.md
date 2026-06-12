# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterContextPOSIX_riscv32.h

## Purpose
Declares the shared POSIX RISC-V 32-bit register context base.

## Important APIs/data structures
The class owns `RegisterInfoPOSIX_riscv32`, declares metadata APIs, GPR/FPR helpers, FPR size, FCSR register-number helper, and pure virtual GPR/FPR read/write hooks.

## Control flow
The base handles metadata and classification while subclasses handle live register transfer.

## Dependencies
Depends on `RegisterInfoInterface`, `RegisterInfoPOSIX_riscv32`, RISC-V register enums, LLDB `RegisterContext`, and logging declarations.

## Integration points
Used by POSIX RISC-V 32 process plugins.

## Risks
Subclasses must implement all GPR/FPR hooks. FCSR numbering must stay aligned with `lldb-riscv-register-enums.h` and register-info metadata.

## Test/build signals
Build signals are successful subclassing and enum consistency.
