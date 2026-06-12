# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterContextPOSIX_riscv64.h

## Purpose
Declares the shared POSIX RISC-V 64-bit register context base.

## Important APIs/data structures
The class owns `RegisterInfoPOSIX_riscv64`, declares metadata APIs, GPR/FPR helpers, FPR size, FCSR register-number helper, and pure virtual GPR/FPR read/write hooks.

## Control flow
The base provides metadata and classification; concrete process contexts provide actual register transfer.

## Dependencies
Depends on `RegisterInfoInterface`, `RegisterInfoPOSIX_riscv64`, RISC-V register enums, LLDB `RegisterContext`, and logging declarations.

## Integration points
Used by POSIX RISC-V 64 process plugins.

## Risks
FCSR and FP register classification must stay aligned with the metadata object. Subclasses must implement all GPR/FPR hooks.

## Test/build signals
Build signals are successful subclassing and enum consistency.
