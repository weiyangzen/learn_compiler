# Research: sources/llvm-project/lldb/source/Plugins/Process/Linux/NativeThreadLinux.h

## Purpose
This header declares LLDB's Linux implementation of `NativeThreadProtocol`. It defines the thread-level API exposed to the process plugin and the private state-transition API used by `NativeProcessLinux`.

## Important APIs/data structures
Public overrides include `GetName`, `GetState`, `GetStopReason`, `GetRegisterContext`, watchpoint/breakpoint set/remove, `GetProcess`, and `GetSiginfo`. Private methods include `Resume`, `SingleStep`, `SetStoppedBySignal`, `IsStopped`, all specialized stop setters, `SetExited`, `RequestStop`, `MaybeLogStateChange`, `SetStopped`, and `AnnotateSyncTagCheckFault`. Members include state, stop info, register-context ownership, stop description, watchpoint/breakpoint index maps, and a single-step workaround object.

## Control flow
`NativeProcessLinux` is declared as a friend and is expected to drive private lifecycle transitions. Public methods expose the thread as a protocol object to higher LLDB layers, while the private methods encode Linux-specific ptrace stop/resume semantics.

## Dependencies
The header depends on `NativeRegisterContextLinux`, `SingleStepCheck`, `NativeThreadProtocol`, LLDB forward declarations, `llvm::StringRef`, and standard containers for maps and ownership.

## Integration points
The owned `NativeRegisterContextLinux` bridges this thread to architecture-specific register contexts. Watchpoint and hardware-breakpoint maps translate process-level requests into per-thread register-context indices.

## Risks
The header's private/public split is important: external callers should not directly mutate state transitions that require process coordination. The maps are keyed by address, so duplicate address handling must align with register-context behavior. The register context is non-null after construction and all public access assumes that invariant.

## Test/build signals
Compile coverage is platform-neutral within the Linux plugin. Runtime signals come from native Linux thread lifecycle tests, stop-reason reporting, and per-thread watchpoint/breakpoint behavior.
