# Research: sources/llvm-project/lldb/source/Plugins/Process/Linux/NativeProcessLinux.cpp

## Purpose
Implements LLDB's native Linux process plugin. It launches and attaches to inferiors, tracks waitpid events, manages Linux threads, reads/writes memory, controls breakpoints, supports inferior syscalls for memory allocation, handles memory tags, and routes Intel PT trace packets.

## Important APIs/data structures
`NativeProcessLinux::Manager` owns SIGCHLD handling and active process registration. `NativeProcessLinux` stores architecture, pending stop notification tid, allocated inferior memory, memory-region cache, and `IntelPTCollector`. Important methods include `Launch`, `Attach`, `Resume`, `Halt`, `Detach`, `Kill`, `ReadMemory`, `WriteMemory`, `AllocateMemory`, `DeallocateMemory`, `ReadMemoryTags`, `WriteMemoryTags`, trace packet handlers, and `PtraceWrapper`.

## Control flow
Launch forks, waits for the exec trap, sets ptrace options, determines architecture, and constructs the process. Attach enumerates tids, attaches each, waits for stops, and sets ptrace options. SIGCHLD handling drains waitpid events and dispatches to owning processes. `MonitorSIGTRAP` handles clone/fork/vfork/exec/exit, breakpoints, watchpoints, and single-step traps. Stop handling requests all running threads to stop, then notifies the delegate once no tracked thread is running.

## Dependencies
The implementation depends on Linux ptrace, waitpid, process_vm_readv, procfs maps/smaps parsing, native Linux threads and register contexts, POSIX process logging, software single-step support, host launch helpers, memory tag managers through register contexts, and Intel PT collector routing.

## Integration points
This file connects lldb-server's process protocol to Linux kernel primitives. It owns `NativeThreadLinux` instances, invokes register-context syscall metadata for inferior mmap/munmap, forwards trace lifecycle events to `IntelPTCollector`, and uses inherited software breakpoint/single-step helpers from native process base classes.

## Risks
Linux wait events can arrive in nondeterministic parent/child order for clone events, so unowned thread tracking is required. `process_vm_readv` partial reads fall back to ptrace word reads. Inferior syscall injection temporarily overwrites executable memory and registers, relying on scope-exit restoration. Memory tag ptrace calls can partially read/write, so loops and error handling must preserve protocol expectations.

## Test/build signals
High-value tests include launch/attach, clone/fork/vfork/exec event handling, signal delivery and ignored signals, breakpoint/watchpoint stops, software single-step on architectures without hardware stepping, memory read/write edge sizes, mmap/munmap allocation, MTE tag access on supported AArch64 systems, and Intel PT trace packet routing.
