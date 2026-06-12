# Research: sources/llvm-project/lldb/source/Plugins/Process/FreeBSD-Kernel-Core/ThreadFreeBSDKernelCore.cpp

## Purpose
Implements FreeBSD kernel-core thread objects and selects the correct architecture-specific register context for each saved PCB.

## Important APIs/data structures
`ThreadFreeBSDKernelCore`, `GetRegisterContext`, `CreateRegisterContextForFrame`, `CalculateStopInfo`, `RegisterContextFreeBSDKernelCore_*`, and `StopInfo::CreateStopReasonWithException`.

## Control flow
The thread stores a name and PCB address. For frame zero it caches and returns a concrete register context based on the target machine; for older frames it asks the unwinder to create a context. Crashed threads get a kernel-panic exception stop reason so LLDB selects them preferentially.

## Dependencies
Depends on LLDB `Thread`, `Unwind`, target architecture, process downcast to `ProcessFreeBSDKernelCore`, and all architecture register-context implementations.

## Integration points
Created by `ProcessFreeBSDKernelCore::DoUpdateThreadList` and used by LLDB stack/register/stop-info presentation for kernel dumps.

## Risks
Unsupported architectures assert. Register context creation uses a mix of `unique_ptr` and raw `new` for register-info objects, so ownership assumptions follow the base context constructors.

## Test/build signals
Thread-list refresh should create named threads, register reads should dispatch by architecture, and crashed threads should show a kernel panic stop reason.
