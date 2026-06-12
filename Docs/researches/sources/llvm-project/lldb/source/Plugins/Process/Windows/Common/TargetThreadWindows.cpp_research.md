# Research: sources/llvm-project/lldb/source/Plugins/Process/Windows/Common/TargetThreadWindows.cpp

## Purpose
Implements LLDB's Windows target-thread wrapper. It owns a `HostThread`, creates the correct architecture-specific Windows register context, handles stop/resume state transitions, sets single-step bits, and retrieves Windows thread names.

## Important APIs and Data Structures
Key methods are the constructor/destructor, `RefreshStateAfterStop`, `GetRegisterContext`, `CreateRegisterContextForFrame`, `CalculateStopInfo`, `DoResume`, and `GetName`. State includes `m_thread_reg_ctx_sp`, `m_host_thread`, and cached `m_name`. A function pointer type models `GetThreadDescription`.

## Control flow
On stop refresh, the thread is suspended, marked stopped, and its register context invalidated. Register-context creation chooses an implementation based on `HostInfo::GetArchitecture().GetMachine()` and compile-time architecture macros, falling back to unwinder-created contexts for nonzero stack frames. Resume optionally sets the CPU single-step bit in flags/PState, then repeatedly calls `ResumeThread` until the suspend count reaches running. `GetName` dynamically loads `Kernel32!GetThreadDescription`.

## Dependencies
This file depends on LLDB host/thread/unwind/logging utilities, Windows host-thread handles, and the architecture-specific register context headers selected by preprocessor macros.

## Integration points
`ProcessWindows` creates `TargetThreadWindows` instances on debugger-connected and thread-create events. Register contexts created here are used by stop handling, breakpoint PC adjustment, watchpoint setup, and expression/unwind machinery.

## Risks
Register-context selection uses host architecture, so foreign-target debugging logs unsupported behavior and may produce no context. `RefreshStateAfterStop` suspends the thread, while `DoResume` must unwind suspend counts correctly. Single-step bit handling is architecture-specific and depends on generic flags register mapping being present.

## Test/Build Signals
Tests should cover context creation for each supported Windows architecture, stepping on x86/x64 and ARM/ARM64, resuming threads with multiple suspend counts, nonzero-frame unwind contexts, and thread-name retrieval on systems with and without `GetThreadDescription`.
