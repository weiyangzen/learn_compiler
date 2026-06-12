# Research: sources/llvm-project/lldb/source/Plugins/Process/FreeBSD-Kernel-Core/RegisterContextFreeBSDKernelCore_arm.h

## Purpose
Declares the ARM register context for FreeBSD kernel core dumps.

## Important APIs/data structures
`RegisterContextFreeBSDKernelCore_arm`, `ReadRegister`, `WriteRegister`, GPR/FPR bank hooks, and stored `m_pcb_addr`.

## Control flow
The class derives from `RegisterContextPOSIX_arm` and uses a PCB address supplied by the thread object to serve register reads.

## Dependencies
Depends on POSIX ARM register context and elf-core register utilities.

## Integration points
Instantiated from `ThreadFreeBSDKernelCore` when the target machine is ARM.

## Risks
The interface exposes write hooks but implementation is read-only. Invalid PCB addresses cause all reads to fail.

## Test/build signals
Successful construction for ARM targets and register reads through the base register-context API are the main signals.
