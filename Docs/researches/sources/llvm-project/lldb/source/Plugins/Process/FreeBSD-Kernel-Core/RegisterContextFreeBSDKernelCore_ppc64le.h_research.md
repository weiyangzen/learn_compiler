# Research: sources/llvm-project/lldb/source/Plugins/Process/FreeBSD-Kernel-Core/RegisterContextFreeBSDKernelCore_ppc64le.h

## Purpose
Declares the ppc64le register context for FreeBSD kernel core dumps.

## Important APIs/data structures
`RegisterContextFreeBSDKernelCore_ppc64le`, `ReadRegister`, `WriteRegister`, and stored PCB address.

## Control flow
The class derives from POSIX ppc64le register context and serves register reads from the PCB address captured at construction.

## Dependencies
Depends on `RegisterContextPOSIX_ppc64le` and elf-core register utilities.

## Integration points
Selected by `ThreadFreeBSDKernelCore` for `llvm::Triple::ppc64le` targets.

## Risks
No register-bank hooks are overridden beyond per-register reads, and writes are unsupported.

## Test/build signals
Compilation and ppc64le target construction are the primary signals.
