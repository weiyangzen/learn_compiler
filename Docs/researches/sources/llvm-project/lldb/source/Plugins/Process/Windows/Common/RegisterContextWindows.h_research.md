# Research: sources/llvm-project/lldb/source/Plugins/Process/Windows/Common/RegisterContextWindows.h

## Purpose
Declares the base class for Windows register contexts. It abstracts native `CONTEXT` caching and exposes common hardware breakpoint operations to all Windows architecture-specific register contexts.

## Important APIs and Data Structures
`RegisterContextWindows` derives from `RegisterContext`. It declares full-register read/write, register-kind conversion, single-step, `GetNumHardwareBreakpointSlots`, `AddHardwareBreakpoint`, `RemoveHardwareBreakpoint`, `GetTriggeredHardwareBreakpointSlotId`, and protected cache/apply methods. It stores `CONTEXT m_context` and `bool m_context_stale`.

## Control flow
Subclasses provide register-count, register-info, register-set, single-register read, and single-register write behavior. The base class owns native context freshness and hardware breakpoint state transitions.

## Dependencies
The header depends on `lldb/Target/RegisterContext.h` and LLDB forward declarations. It also relies on Windows `CONTEXT` being available through the surrounding Windows build includes.

## Integration points
It is inherited by the ARM, ARM64, x86, and x64 Windows register contexts. `TargetThreadWindows` stores instances through `RegisterContextSP`, and `ProcessWindows` downcasts to this base for watchpoint management.

## Risks
The public hardware breakpoint API assumes exactly four slots, matching x86/x64 debug registers but not necessarily all architectures. The header exposes no RAII guard for thread suspension; correctness is in the implementation.

## Test/Build Signals
Builds should verify this header compiles under each Windows architecture gate. Tests should validate subclass overrides and shared full-context serialization.
