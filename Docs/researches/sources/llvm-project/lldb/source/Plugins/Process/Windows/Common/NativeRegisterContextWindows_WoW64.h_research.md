# Research: sources/llvm-project/lldb/source/Plugins/Process/Windows/Common/NativeRegisterContextWindows_WoW64.h

## Purpose
`NativeRegisterContextWindows_WoW64.h` declares the WoW64 register-context class used to debug 32-bit x86 processes from a 64-bit Windows LLDB host.

## Important APIs/data structures
- `NativeRegisterContextWindows_WoW64` derives from `NativeRegisterContextWindows`.
- It overrides register-set, single-register, all-register, and hardware-watchpoint APIs.
- Protected helpers divide general-purpose register and debug-register reads/writes.
- Private `ApplyHardwareBreakpoint` programs the selected watchpoint slot; `IsGPR` and `IsDR` classify LLDB register numbers.

## Control flow
The x86_64 factory creates this class when `target_arch.GetAddressByteSize() == 4`. Public read/write methods dispatch to GPR or DR helpers based on LLDB register-number ranges.

## Dependencies
The header is guarded for x86_64 builds and depends on x86 register contexts, x86 register enums, and the common Windows register-context base.

## Integration points
It shares the same native-thread and native-process interfaces as other Windows register contexts, allowing WoW64 targets to work through the common `NativeThreadWindows` API.

## Risks
The class exposes only one register set in its declaration/implementation, so clients expecting floating-point or vector state for WoW64 may receive unimplemented errors. Conditional compilation means non-x86_64 builds will not provide this type.

## Test/build signals
Build coverage on x86_64 Windows should instantiate the class through the factory. Runtime signals are successful `register read`, `register write`, process stepping, and hardware watchpoint behavior in a 32-bit inferior.
