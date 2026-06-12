# Research: sources/llvm-project/lldb/source/Plugins/Process/Linux/NativeProcessLinux.h

## Purpose
Declares LLDB's native Linux process implementation and manager, including process control, memory access, thread tracking, tracing, ptrace utilities, and Linux-specific event handling hooks.

## Important APIs/data structures
`NativeProcessLinux` derives from `NativeProcessELF` and privately from `NativeProcessSoftwareSingleStep`. The nested `Manager` launches, attaches, tracks active processes, and collects thread events. The process class exposes protocol overrides for resume, halt, detach, signal, interrupt, kill, memory, allocation, memory tags, threads, breakpoints, module load addresses, trace packets, and architecture access.

## Control flow
The header divides public protocol operations from private event-monitoring methods. Private methods handle wait statuses, SIGTRAP subtypes, clone/fork/vfork, thread creation/death, stop coordination, resume of individual threads, process stop/resume tracer hooks, and ptrace event messages.

## Dependencies
The declaration depends on LLDB host/process abstractions, Linux and POSIX host support, ELF native process support, software single-step support, `NativeThreadLinux`, `IntelPTCollector`, memory-region metadata, and LLVM containers.

## Integration points
`NativeProcessLinux` is the central owner that ties `NativeThreadLinux`, `NativeRegisterContextLinux`, `IntelPTCollector`, and inherited breakpoint/memory mechanisms together. `PtraceWrapper` is the common ptrace entry point used by Linux register contexts in this work item.

## Risks
The class coordinates many state machines: ptrace wait state, LLDB process state, thread states, pending stop notifications, and trace state. Any new event path must keep `m_pending_notification_tid`, thread lists, and tracer notifications consistent.

## Test/build signals
Header build signals include matching method signatures with `NativeProcessProtocol`. Runtime validation should cover manager launch/attach, supported extensions, trace support, thread lookup/current thread, and all private event paths through integration tests.
