# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterContextPOSIX_riscv32.cpp

## Purpose
Implements the shared POSIX RISC-V 32-bit register metadata layer.

## Important APIs/data structures
Important APIs include register count, GPR size, size/offset lookup, register info/set lookup, and `IsGPR`/`IsFPR` classification. It owns `RegisterInfoPOSIX_riscv32`.

## Control flow
Construction stores the metadata object. Queries delegate to it. GPR classification compares against `eRegsetMaskDefault`; FPR classification compares against `eRegsetMaskFP`. Invalidation is a no-op.

## Dependencies
Depends on the paired header, `RegisterInfoPOSIX_riscv32`, RISC-V register enums, and LLDB register utility headers.

## Integration points
Used by concrete POSIX RISC-V 32-bit process plugins that implement GPR/FPR transfer.

## Risks
`GetRegisterSetCount` returns `m_register_info_up->GetRegisterCount()` rather than a register-set count, which is a notable risk if callers expect the number of sets. Size/offset helpers assume valid indices.

## Test/build signals
Build signals include successful RISC-V metadata calls. Runtime signals include correct RISC-V 32 register enumeration, GPR/FPR classification, and register-set count behavior.
