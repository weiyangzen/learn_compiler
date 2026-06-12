# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/ThreadMemory.h

## Purpose
This header declares LLDB thread classes backed by memory and optionally by another real thread. They support operating system plugins that synthesize threads from saved register data while preserving LLDB's normal `Thread` interface.

## Important APIs/data structures
`ThreadMemory` derives from `lldb_private::Thread` and stores `m_register_data_addr` plus optional `m_backing_thread_sp`. It overrides register-context creation, stop-info calculation, resume/refresh/stack clearing, backing-thread management, queue metadata accessors, and `IsOperatingSystemPluginThread`. `ThreadMemoryProvidingName` adds a name override. `ThreadMemoryProvidingNameAndQueue` adds a value object and queue-name override.

## Control flow
Most inline methods delegate to `m_backing_thread_sp` when present and return conservative defaults otherwise. `ClearBackingThread` clears the reciprocal backed-thread relationship before resetting the pointer. `SetBackingThread` stores the backing thread and calls `SetBackedThread(*this)`.

## Dependencies
The header depends on `<string>`, `lldb/Target/Thread.h`, LLDB smart pointer types, `ValueObjectSP`, `QueueSP`, `QueueKind`, `LazyBool`, and `llvm::StringRef` through included LLDB headers.

## Integration points
Operating system plugins can choose the base memory-backed thread, a named variant, or a named-and-queued variant depending on data availability. The class integrates with LLDB thread lists, unwinding, register contexts, stop reasons, queue display, and native/backed thread relationships.

## Risks
Many queue methods in `ThreadMemoryProvidingNameAndQueue` explicitly ignore the queue override and fall back to base `Thread` behavior. `SetBackingThread` assumes a non-null shared pointer before dereferencing. Delegation can hide stale backing-thread state if the relationship is not cleared when the native thread disappears.

## Test/build signals
Tests should cover backing-thread delegation/defaults, name and queue-name overrides, clearing reciprocal backing relationships, OS-plugin thread classification, and behavior when no backing thread is present.
