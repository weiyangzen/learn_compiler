# Research: sources/llvm-project/lldb/source/Plugins/Process/Windows/Common/RegisterContextWindows.cpp

## Purpose
Implements the shared base register context for Windows target threads. It caches and applies a native Windows `CONTEXT`, supports whole-context read/write, maps register kinds by scanning register metadata, and implements x86/x64 hardware debug-register watchpoints.

## Important APIs and Data Structures
The important methods are `InvalidateAllRegisters`, `ReadAllRegisterValues`, `WriteAllRegisterValues`, `ConvertRegisterKindToRegisterNumber`, `HardwareSingleStep`, `AddHardwareBreakpoint`, `RemoveHardwareBreakpoint`, `GetTriggeredHardwareBreakpointSlotId`, `CacheAllRegisterValues`, and `ApplyAllRegisterValues`. The central data structure is `m_context`, a Windows `CONTEXT`, guarded by `m_context_stale`.

## Control flow
Reads call `CacheAllRegisterValues` when the context is stale. Caching suspends the underlying host thread, calls `GetThreadContext`, resumes the thread, and marks the cache valid. Writes update `m_context` and call `SetThreadContext`. Hardware watchpoint setup validates slot and size, updates `Dr0`-`Dr3` and `Dr7`, and applies the full context. Trigger detection checks `Dr6`.

## Dependencies
This file depends on Windows thread/context APIs, `HostThreadWindows`, `DataBufferHeap`, `Status`, `TargetThreadWindows`, `ProcessWindowsLog`, and LLDB register abstractions.

## Integration points
Architecture-specific Windows register contexts inherit from this class and use its cache/apply helpers. `ProcessWindows` uses its hardware-breakpoint methods to implement LLDB watchpoints. `TargetThreadWindows` invalidates this context after stops.

## Risks
Suspending and resuming threads around `GetThreadContext` must not leak a suspended state on failure; this implementation returns immediately if `GetThreadContext` fails after suspension, which is a lifecycle risk. Hardware debug register logic is compiled only for x86/x64 and silently unsupported elsewhere. Whole-context writes can overwrite stale fields if callers bypass cache discipline.

## Test/Build Signals
Tests should cover register read/write, invalidation after stop, watchpoint slot add/remove/trigger on x86/x64, unsupported hardware breakpoint behavior on other architectures, and error handling when Windows context APIs fail.
