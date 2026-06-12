# Research: sources/llvm-project/lldb/source/Plugins/Process/FreeBSD-Kernel-Core/RegisterContextFreeBSDKernelCore_ppc64le.cpp

## Purpose
Reads saved PowerPC64 little-endian register state from a FreeBSD kernel-core PCB.

## Important APIs/data structures
`RegisterContextFreeBSDKernelCore_ppc64le`, `ReadRegister`, `WriteRegister`, POSIX ppc64le register context, and PPC64LE register enums.

## Control flow
`ReadRegister` reads a PCB mirror containing context registers, CR, SP, TOC, and LR. It maps r1 from SP, r2 from TOC, r12-r31 from the context array, PC/LR from LR, and CR from the saved CR field. Writes are disabled.

## Dependencies
Depends on FreeBSD powerpc PCB layout, little-endian helpers, LLDB process memory reads, and POSIX ppc64le register info.

## Integration points
Created by `ThreadFreeBSDKernelCore` for ppc64le kernel dumps.

## Risks
The mapping assumes little-endian PPC64 and only exposes saved context registers. PC is synthesized from LR, which may not be the exact faulting instruction.

## Test/build signals
ppc64le kernel dump tests should validate r1/r2/LR/CR and callee-saved register display.
