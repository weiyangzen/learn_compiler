# Research: sources/llvm-project/lldb/source/Plugins/Process/FreeBSD-Kernel-Core/ThreadFreeBSDKernelCore.h

## Purpose
Declares the FreeBSD kernel-core thread representation.

## Important APIs/data structures
`ThreadFreeBSDKernelCore`, `GetName`, `SetName`, `GetRegisterContext`, `CreateRegisterContextForFrame`, `CalculateStopInfo`, `SetIsCrashedThread`, cached register context, PCB address, and crash flag.

## Control flow
The class stores thread metadata collected from the kernel dump and lazily creates register contexts when LLDB asks for registers or stack frames.

## Dependencies
Depends on LLDB `Thread`, register-context shared pointers, and core LLDB address/TID types.

## Integration points
Used exclusively by the FreeBSD kernel-core process plugin's thread-list update path.

## Risks
Name and crash state are mutable after construction, so refresh code must update them consistently with the dump's current thread selection.

## Test/build signals
Thread display names and crashed-thread stop-info behavior are the runtime signals.
