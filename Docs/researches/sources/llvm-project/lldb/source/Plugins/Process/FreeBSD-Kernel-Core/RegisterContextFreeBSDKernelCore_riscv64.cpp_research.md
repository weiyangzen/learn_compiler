# Research: sources/llvm-project/lldb/source/Plugins/Process/FreeBSD-Kernel-Core/RegisterContextFreeBSDKernelCore_riscv64.cpp

## Purpose
Reads saved RISC-V 64 register state from a FreeBSD kernel-core PCB.

## Important APIs/data structures
`RegisterContextFreeBSDKernelCore_riscv64`, `ReadGPR`, `ReadFPR`, `ReadRegister`, `WriteRegister`, and RISC-V LLDB register enums.

## Control flow
`ReadRegister` reads a PCB mirror containing ra, sp, gp, tp, and s registers, maps RA as both PC and RA, maps sp/gp/tp directly, and maps fp/s1-s11 through the saved `s` array. Writes are disabled.

## Dependencies
Depends on FreeBSD riscv64 PCB layout, little-endian helpers, process memory reads, and POSIX RISC-V register info.

## Integration points
Created by `ThreadFreeBSDKernelCore` for riscv64 kernel dumps.

## Risks
PC is synthesized from RA to approximate return state, not a full trapframe. Only saved registers are available.

## Test/build signals
riscv64 kernel dump tests should verify RA-as-PC behavior and callee-saved register mapping.
