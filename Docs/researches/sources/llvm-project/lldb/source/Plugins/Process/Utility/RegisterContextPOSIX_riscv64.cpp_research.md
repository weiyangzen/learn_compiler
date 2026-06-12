# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterContextPOSIX_riscv64.cpp

## Purpose
Implements the shared POSIX RISC-V 64-bit register metadata layer.

## Important APIs/data structures
Important APIs include register count, GPR size, size/offset lookup, register info/set lookup, and `IsGPR`/`IsFPR` classification. It owns `RegisterInfoPOSIX_riscv64`.

## Control flow
Construction stores the metadata object. Queries delegate to it. GPR classification checks the GP register set; FPR classification delegates to `IsFPReg`. Invalidation is a no-op.

## Dependencies
Depends on the paired header, `RegisterInfoPOSIX_riscv64`, RISC-V register enums, and LLDB register utility headers.

## Integration points
Used by concrete POSIX RISC-V 64-bit process plugins that implement GPR/FPR register I/O.

## Risks
The base assumes metadata accurately reports FP registers and set counts. Size/offset helpers assume valid indices.

## Test/build signals
Build signals include successful RISC-V 64 metadata calls. Runtime signals include correct register-set display, GPR/FPR classification, and live register access in subclasses.
