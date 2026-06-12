# Research: sources/llvm-project/lldb/source/Plugins/Process/FreeBSD-Kernel-Core/RegisterContextFreeBSDKernelCore_i386.h

## Purpose
Declares the i386 register context for FreeBSD kernel core dumps.

## Important APIs/data structures
`RegisterContextFreeBSDKernelCore_i386`, `ReadRegister`, `WriteRegister`, bank hooks, and `m_pcb_addr`.

## Control flow
The class derives from POSIX x86 register context and reads register data from a PCB address supplied at construction.

## Dependencies
Depends on `RegisterContextPOSIX_x86` and elf-core register utilities.

## Integration points
Selected by `ThreadFreeBSDKernelCore` for `llvm::Triple::x86` targets.

## Risks
Postmortem write hooks are present but unsupported; invalid PCB data causes failed register reads.

## Test/build signals
Successful x86 register-context construction and register reads through LLDB's register APIs are the signals.
