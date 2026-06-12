# Research: sources/llvm-project/lldb/source/Plugins/Process/FreeBSD-Kernel-Core/RegisterContextFreeBSDKernelCore_x86_64.h

## Purpose
Declares the x86_64 register context for FreeBSD kernel core dumps.

## Important APIs/data structures
`RegisterContextFreeBSDKernelCore_x86_64`, per-register read/write, GPR/FPR hooks, and `m_pcb_addr`.

## Control flow
The class derives from POSIX x86 register context and uses the PCB address to produce read-only register values.

## Dependencies
Depends on `RegisterContextPOSIX_x86` and elf-core register utilities.

## Integration points
Selected by `ThreadFreeBSDKernelCore` for `llvm::Triple::x86_64` targets.

## Risks
Write hooks are declared for interface conformance but return failure in implementation.

## Test/build signals
Successful construction for x86_64 targets and register reads through LLDB's register context API are the signals.
