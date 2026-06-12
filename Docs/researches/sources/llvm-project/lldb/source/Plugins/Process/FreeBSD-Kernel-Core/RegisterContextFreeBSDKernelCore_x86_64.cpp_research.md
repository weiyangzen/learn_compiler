# Research: sources/llvm-project/lldb/source/Plugins/Process/FreeBSD-Kernel-Core/RegisterContextFreeBSDKernelCore_x86_64.cpp

## Purpose
Reads saved x86_64 register state from a FreeBSD kernel-core PCB.

## Important APIs/data structures
`RegisterContextFreeBSDKernelCore_x86_64`, `ReadGPR`, `ReadFPR`, `ReadRegister`, `WriteRegister`, POSIX x86 register context, and x86_64 LLDB register enums.

## Control flow
`ReadRegister` reads a PCB mirror with r15, r14, r13, r12, rbp, rsp, rbx, and rip, maps those saved registers, and synthesizes CS/SS selector values. Write paths are disabled.

## Dependencies
Depends on FreeBSD amd64 PCB layout, process memory reads, endian helpers, and POSIX x86 register info.

## Integration points
Created by `ThreadFreeBSDKernelCore` for x86_64 FreeBSD kernel dumps.

## Risks
Only PCB-saved registers and synthetic selectors are exposed, so volatile registers are unavailable. Selector constants must match kernel expectations.

## Test/build signals
x86_64 kernel dump tests should confirm saved RIP/RSP/RBP and selector values.
