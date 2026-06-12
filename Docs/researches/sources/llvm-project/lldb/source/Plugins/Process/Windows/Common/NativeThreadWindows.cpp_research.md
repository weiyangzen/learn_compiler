# Research: sources/llvm-project/lldb/source/Plugins/Process/Windows/Common/NativeThreadWindows.cpp

## Purpose
`NativeThreadWindows.cpp` implements Windows native-thread control for LLDB's native process backend. It suspends, resumes, single-steps, reports stop reasons, and forwards watchpoint operations to the register context.

## Important APIs/data structures
- Constructor stores `HostThread`, initializes the native thread ID, and creates the architecture-specific `NativeRegisterContextWindows`.
- `DoStop` calls `SuspendThread`, invalidates cached registers, and marks the thread stopped.
- `DoResume` optionally sets the CPU single-step bit, then repeatedly calls `ResumeThread` until the suspend count reaches zero.
- `SetStopReason` and `GetStopReason` manage `ThreadStopInfo` plus a textual description.
- Watchpoint methods maintain `m_watchpoint_index_map` and call register-context hardware watchpoint APIs.

## Control flow
Process-level events call `DoStop` for all threads when a stop is needed. Resume actions later call `DoResume` per thread. For stepping, the method edits flags through the register context before resuming. Watchpoint add/remove requests update both debug registers and the local address-to-index map.

## Dependencies
The file depends on `NativeProcessWindows`, `NativeRegisterContextWindows`, LLDB host thread wrappers, Win32 `SuspendThread`/`ResumeThread`, architecture triples, and LLDB state/logging utilities.

## Integration points
`NativeProcessWindows` owns these objects in its native thread list and uses them for stop-state reporting and register access. Register contexts depend on the stored host thread handle.

## Risks
Resume loops depend on Windows suspend-count semantics and can expose errors if another component manipulates suspend counts. Single-step support is hard-coded for x86/x64 trap flag and ARM/ARM64 PState SS bit, with unsupported architectures only logged. Hardware breakpoints are unimplemented even though watchpoints are wired.

## Test/build signals
Tests should cover halt, resume, step, stop-reason reporting, watchpoint setup/removal, and unsupported hardware breakpoint errors. Register invalidation on stop is important for correctness tests that read registers after stepping or breakpoints.
