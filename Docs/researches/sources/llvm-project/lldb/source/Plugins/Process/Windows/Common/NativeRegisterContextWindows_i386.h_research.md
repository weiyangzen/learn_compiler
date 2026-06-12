# Research: sources/llvm-project/lldb/source/Plugins/Process/Windows/Common/NativeRegisterContextWindows_i386.h

## Purpose
`NativeRegisterContextWindows_i386.h` declares the native i386 Windows register context.

## Important APIs/data structures
- `NativeRegisterContextWindows_i386` derives from `NativeRegisterContextWindows`.
- It overrides register-set, register read/write, all-register read/write, and hardware-watchpoint APIs.
- Protected helpers cover GPR and debug-register reads/writes.
- Private `ApplyHardwareBreakpoint`, `IsGPR`, and `IsDR` implement watchpoint programming and register classification.

## Control flow
The class is returned by the i386-specific factory. Public register operations route to GPR or DR helpers based on LLDB register numbers; watchpoint operations use the private apply helper after choosing a hardware slot.

## Dependencies
The header is guarded for i386 builds and depends on x86 register-context utilities, x86 register enums, and the common Windows register-context base.

## Integration points
It is the architecture-specific register provider behind `NativeThreadWindows` on 32-bit x86 Windows. `NativeProcessWindows` calls its watchpoint query APIs through the base interface.

## Risks
The header does not declare FPR methods, matching the implementation's limited register-set exposure. Conditional compilation means cross-build users must rely on the factory from the active architecture file.

## Test/build signals
Compile-time signals validate override compatibility. Runtime signals include successful `register read/write`, process stepping, all-register snapshots, and watchpoint set/hit/clear on i386 Windows.
