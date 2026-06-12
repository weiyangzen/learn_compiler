# Research: sources/llvm-project/lldb/source/Plugins/Process/FreeBSD-Kernel-Core/RegisterContextFreeBSDKernelCore_i386.cpp

## Purpose
Reads saved i386 register state from a FreeBSD kernel-core PCB.

## Important APIs/data structures
`RegisterContextFreeBSDKernelCore_i386`, `ReadGPR`, `ReadFPR`, `ReadRegister`, `WriteRegister`, and i386 LLDB register enums.

## Control flow
`ReadRegister` reads a local mirror of FreeBSD i386 `struct pcb` fields from the PCB address and maps edi, esi, ebp, esp, and eip to LLDB register values. Writes are disabled.

## Dependencies
Depends on FreeBSD i386 PCB layout, LLDB process memory reads, endian helpers, and POSIX x86 register context.

## Integration points
Created by `ThreadFreeBSDKernelCore` for x86 kernel dumps.

## Risks
Only a subset of saved registers is exposed; ebx is present in the mirror but not returned by the switch mapping. Layout or PCB-address errors make reads fail.

## Test/build signals
i386 kernel dump tests should validate saved stack/frame/instruction pointer reads and write failure behavior.
