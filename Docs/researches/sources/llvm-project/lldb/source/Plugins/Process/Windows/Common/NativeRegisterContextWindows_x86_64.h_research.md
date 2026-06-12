# Research: sources/llvm-project/lldb/source/Plugins/Process/Windows/Common/NativeRegisterContextWindows_x86_64.h

## Purpose
`NativeRegisterContextWindows_x86_64.h` declares the native x86_64 Windows register context.

## Important APIs/data structures
- `NativeRegisterContextWindows_x86_64` derives from `NativeRegisterContextWindows`.
- It overrides register-set, register read/write, all-register read/write, and hardware-watchpoint APIs.
- Protected helpers split GPR, FPR, and debug-register access.
- Private `ApplyHardwareBreakpoint`, `IsGPR`, `IsFPR`, and `IsDR` support classification and watchpoint programming.

## Control flow
The class is constructed by the x86_64 factory for native 64-bit targets. Public read/write methods dispatch by LLDB register-number range, while watchpoint setup uses the private apply helper after finding a vacant slot.

## Dependencies
The header is guarded for x86_64 builds and depends on x86 register context utilities, x86 register enums, and the common Windows register-context base.

## Integration points
It is the register implementation behind `NativeThreadWindows` for native x64 Windows inferiors. The sibling WoW64 class is selected by the same architecture-specific factory for 32-bit targets.

## Risks
The header models XMM-level FPR access but not extended vector states. Hardware breakpoint naming is reused internally for watchpoint programming, so callers must distinguish LLDB hardware breakpoints from debug-register watchpoints.

## Test/build signals
Compile-time signals validate override compatibility on x64 Windows. Runtime tests should cover register access, XMM reads/writes, all-register snapshots, stepping, and hardware watchpoint set/hit/clear.
