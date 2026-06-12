# Research: sources/llvm-project/lldb/source/Plugins/Process/FreeBSD-Kernel-Core/ProcessFreeBSDKernelCore.h

## Purpose
Declares the FreeBSD kernel core postmortem process plugin.

## Important APIs/data structures
`ProcessFreeBSDKernelCore`, plugin factory and lifecycle methods, `CanDebug`, `GetPluginCommandObject`, `DoLoadCore`, `GetDynamicLoader`, `DoDestroy`, memory read/write overrides, thread-list update, `FindSymbol`, and private `libkvm` state.

## Control flow
The class extends `PostMortemProcess`, owns a `kvm_t` handle after core load, and exposes protected hooks for thread and memory access.

## Dependencies
Depends on LLDB debugger/process APIs and FreeBSD `<kvm.h>`.

## Integration points
Consumed by plugin registration and by `ThreadFreeBSDKernelCore`, which downcasts its process to obtain target architecture and memory access.

## Risks
The raw `kvm_t *` lifetime must match core loading/destruction. The friend command object can force thread refresh and must preserve process state invariants.

## Test/build signals
Compilation on FreeBSD and successful creation through the process plugin factory are the main signals.
