# Research: sources/llvm-project/lldb/source/Plugins/Process/Windows/Common/NativeRegisterContextWindows_arm.h

## Purpose
`NativeRegisterContextWindows_arm.h` declares the 32-bit ARM Windows native register context.

## Important APIs/data structures
- `NativeRegisterContextWindows_arm` derives from `NativeRegisterContextWindows`.
- It overrides register-set queries, single-register reads/writes, all-register save/restore, and hardware-watchpoint methods.
- Protected helpers split GPR and FPR read/write logic.
- Private `IsGPR` and `IsFPR` classify LLDB ARM register numbers.

## Control flow
The class is created by the ARM-specific factory and then called through the base `NativeRegisterContextWindows` interface by `NativeThreadWindows`. Read/write methods dispatch to GPR or FPR helpers; watchpoint methods currently report unsupported behavior in the implementation.

## Dependencies
The header is guarded for ARM builds and depends on ARM register enums plus the common Windows register-context base.

## Integration points
It integrates with `NativeThreadWindows` and `NativeProcessWindows` as the register implementation for ARM Windows inferiors. Its method signatures satisfy `NativeRegisterContextRegisterInfo` expectations.

## Risks
The declared `SetHardwareWatchpointWithIndex` is not an override of the common watchpoint API and is implemented as unimplemented support. Consumers must not assume hardware watchpoints are available on ARM Windows.

## Test/build signals
Compile-time override checks validate base API compatibility. Runtime tests should cover register access and all-register operations on ARM, plus unsupported watchpoint behavior.
