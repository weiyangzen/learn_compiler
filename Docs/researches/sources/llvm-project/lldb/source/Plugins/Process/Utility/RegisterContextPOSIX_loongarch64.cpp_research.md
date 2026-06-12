# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterContextPOSIX_loongarch64.cpp

## Purpose
Implements the shared POSIX LoongArch64 register metadata layer.

## Important APIs/data structures
Important APIs include register count, GPR size, register size/offset, register info/set lookup, and classification helpers `IsGPR`, `IsFPR`, `IsLSX`, and `IsLASX`.

## Control flow
Construction stores a `RegisterInfoPOSIX_loongarch64`. All metadata queries delegate to it. Classification compares the register's set mask against GP, FP, LSX, or LASX set identifiers. Invalidation is a no-op.

## Dependencies
Depends on the paired header, `RegisterInfoPOSIX_loongarch64`, and LLDB register-context utility headers.

## Integration points
Used by concrete POSIX LoongArch64 process plugins that implement GPR/FPR and optional LSX/LASX register transfer.

## Risks
The base provides default false read/write hooks for LSX and LASX in the header, so optional vector registers may appear unavailable unless subclasses override them. Size/offset helpers assume valid register indices.

## Test/build signals
Build signals include successful LoongArch64 metadata calls. Runtime signals include correct GP/FP/LSX/LASX set enumeration and register-size/offset mapping.
