# Research: sources/llvm-project/lldb/source/Plugins/Process/FreeBSD-Kernel-Core/ProcessFreeBSDKernelCore.cpp

## Purpose
Implements postmortem debugging of FreeBSD kernel crash dumps through `libkvm`, including plugin commands, core loading, kernel virtual-memory reads, thread discovery, and kernel displacement setup.

## Important APIs/data structures
`ProcessFreeBSDKernelCore`, `PluginProperties`, `CommandObjectProcessFreeBSDKernelCoreRefreshThreads`, `CreateInstance`, `DoLoadCore`, `GetDynamicLoader`, `DoUpdateThreadList`, `DoReadMemory`, `DoWriteMemory`, `FindSymbol`, `SetKernelDisplacement`, `PrintUnreadMessage`, and `kvm_*` calls.

## Control flow
Plugin creation accepts core files and registers a refresh-threads command. `DoLoadCore` opens the dump with `kvm_open2`, configures target state, sets kernel displacement, and updates threads. Thread refresh reads kernel symbols and process/thread structures from the dump to create `ThreadFreeBSDKernelCore` objects with PCB addresses and names. Memory reads go through `kvm_read`, while writes are rejected.

## Dependencies
Depends on FreeBSD `libkvm`, kernel symbol names/layout expectations, LLDB `PostMortemProcess`, target image/symbol APIs, command infrastructure, generated plugin properties, and `ThreadFreeBSDKernelCore`.

## Integration points
Connects LLDB's process/core-file model to FreeBSD kernel dumps. Thread objects then choose architecture-specific register contexts to expose saved PCB state.

## Risks
Kernel structure offsets, symbol availability, and dump compatibility are fragile across FreeBSD versions. Unreadable memory warnings are intentionally throttled. Write attempts must remain disabled for postmortem safety.

## Test/build signals
Signals include plugin registration, `process plugin packet freebsd-kernel-core refresh-threads`, successful `kvm_open2`, target stopped state after load, thread list population, and readable kernel virtual memory.
