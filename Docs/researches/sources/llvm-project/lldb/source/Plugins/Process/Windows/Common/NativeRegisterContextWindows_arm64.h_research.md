# Research: sources/llvm-project/lldb/source/Plugins/Process/Windows/Common/NativeRegisterContextWindows_arm64.h

## Purpose
`NativeRegisterContextWindows_arm64.h` declares the ARM64 Windows native register context and its bridge to LLDB's ARM64 hardware debug-register helper.

## Important APIs/data structures
- `NativeRegisterContextWindows_arm64` derives from both `NativeRegisterContextWindows` and `NativeRegisterContextDBReg_arm64`.
- It overrides register-set, single-register, and all-register methods.
- Protected helpers handle GPR and FPR reads/writes.
- Private overrides `ReadHardwareDebugInfo` and `WriteHardwareDebugRegs` connect the generic ARM64 DBReg logic to Windows `CONTEXT`.

## Control flow
The class is constructed by the ARM64 factory. LLDB register operations enter through the common native-register interface, while watchpoint operations from the DBReg base call the private hardware-debug read/write overrides.

## Dependencies
The header is guarded for ARM64 builds and depends on ARM64 DBReg support, POSIX ARM64 register metadata, ARM64 register enums, and the common Windows register-context base.

## Integration points
This is the register implementation used by `NativeThreadWindows` for ARM64 Windows inferiors. It allows `NativeProcessWindows` watchpoint handling to use the common ARM64 debug-register utility instead of duplicating control-bit logic.

## Risks
Multiple inheritance increases the need for consistent method resolution between native register APIs and DBReg APIs. Hardware breakpoint/watchpoint capability is constrained by the implementation's hard-coded platform assumptions.

## Test/build signals
Build coverage on ARM64 Windows verifies the inheritance and override contracts. Runtime signals include normal register access, all-register snapshots, stepping, and DBReg-backed watchpoint set/hit/clear behavior.
