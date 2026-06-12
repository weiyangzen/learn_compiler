# Research: sources/llvm-project/lldb/include/lldb/Host/common/NativeProcessProtocol.h

## Purpose
Declares the central abstract interface used by LLDB's native debugging backends to launch, attach, control, inspect, and report an inferior process.

## Important APIs and Data Structures
`NativeProcessProtocol` defines lifecycle operations (`Resume`, `Halt`, `Detach`, `Signal`, `Kill`), memory and memory-tag APIs, library-list queries (`SVR4LibraryInfo`, `LoadedLibraryInfo`), breakpoint/watchpoint helpers, thread iteration, exit status, tracing hooks, extension flags, and core-dump support. `NativeDelegate` receives process state, exec, and subprocess notifications. `Manager` launches or attaches processes under a `MainLoop`.

## Control Flow
The manager creates a concrete native process, which stores pid, state, thread list, stop id, breakpoint/watchpoint maps, and delegate reference. State changes notify the delegate, thread updates refresh `NativeThreadProtocol` objects, memory/breakpoint calls dispatch to concrete platform code, and optional tracing/library/core features return structured errors until overridden.

## Dependencies
Depends on native breakpoint/thread/watchpoint headers, Host/MainLoop, `ArchSpec`, iterable locking, `Status`, trace packet types, LLVM error/memory-buffer utilities, mutexes, and standard containers.

## Integration Points
This is the integration point between lldb-server/gdb-remote, platform native process plugins, register contexts, thread abstractions, tracing, memory access, and process state event delivery.

## Risks
The contract spans concurrency, state transitions, and target memory mutation. Risks include deadlocks around recursive mutexes, stale thread lists, mismatched stop ids, unsynchronized software-breakpoint opcode restoration, and advertising unsupported protocol extensions.

## Test/Build Signals
Signals include native process plugin builds, lldb-server gdb-remote tests, launch/attach/resume/kill tests, memory read/write tests, breakpoint/watchpoint tests, tracing packet tests, and platform-specific process tests.
