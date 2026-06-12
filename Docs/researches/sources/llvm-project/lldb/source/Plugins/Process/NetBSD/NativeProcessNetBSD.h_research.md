# Research: sources/llvm-project/lldb/source/Plugins/Process/NetBSD/NativeProcessNetBSD.h

## Purpose
`NativeProcessNetBSD.h` declares the native NetBSD process class and manager used by LLDB's native debugging stack.

## Important APIs/data structures
`NativeProcessNetBSD` derives from `NativeProcessELF`. The nested `Manager` overrides `Launch`, `Attach`, and `GetSupportedExtensions`. Process overrides include `Resume`, `Halt`, `Detach`, `Signal`, `Interrupt`, `Kill`, memory region queries, memory IO, shared-library info address, thread updates, software breakpoint setting, loaded module lookup, auxv, and `SaveCore`. Static helpers expose `PtraceWrapper` and `StopProcess`.

## Control flow
Public methods implement the `NativeProcessProtocol` surface, while private methods handle thread bookkeeping, signal callbacks, clone handling, memory-map population, SIGCHLD processing, attach, trace setup, and thread reinitialization.

## Dependencies
The header depends on `NativeProcessELF`, `MemoryRegionInfo`, `ArchSpec`, `FileSpec`, and `NativeThreadNetBSD`.

## Integration points
The class is the NetBSD implementation behind LLDB native process operations. Register contexts use `PtraceWrapper`, threads use process architecture and ptrace helpers, and the inherited ELF layer uses `GetAuxvData`.

## Risks
The class keeps `MainLoop &m_main_loop` by reference, so lifetime must outlive the process object. Private thread-list operations assume callers maintain consistency and positive LWP IDs. Memory-region support uses a lazy capability flag.

## Test/build signals
Build signals validate override signatures against `NativeProcessProtocol` and `NativeProcessELF`. Runtime signals include manager extension negotiation and process/thread lifecycle correctness.
