# Research: sources/llvm-project/lldb/source/Plugins/Process/Linux/NativeRegisterContextLinux_arm.cpp

## Purpose
Implements the Linux ARM native register context, including GPR, VFP/FPR, TLS register access, full register save/restore, and hardware debug register support for watchpoints and breakpoints.

## Important APIs/data structures
The class stores `m_gpr_arm`, `RegisterInfoPOSIX_arm::FPU`, and `RegisterInfoPOSIX_arm::TLS`. It uses `RegisterInfoPOSIX_arm` for register-set metadata. Hardware debug state comes from `NativeRegisterContextDBReg_arm` members and is refreshed through `ReadHardwareDebugInfo` and written through `WriteHardwareDebugRegs`.

## Control flow
Construction initializes register buffers and default debug-register limits. `ReadRegister` routes FPRs through `ReadFPR`, TLS through `ReadTLS`, and GPRs through raw register reads, including subregister adjustment. `WriteRegister` writes GPRs directly, patches FPR storage before `WriteFPR`, and rejects TLS writes. Full save/restore serializes GPR, FPR, and TLS, but restore writes only GPR and FPR because TLS writes are not implemented.

## Dependencies
The implementation depends on Linux ptrace requests for ARM GPR, VFP, TLS, and hardware breakpoint registers; on `NT_PRSTATUS`, `NT_ARM_VFP`, and `NT_ARM_TLS` regsets for non-`__arm__` builds; on `NativeProcessLinux::PtraceWrapper`; and on ARM64 debug-register helper functions when compiled for AArch64 hosts.

## Integration points
The file provides `NativeRegisterContextLinux::CreateHostNativeRegisterContextLinux` and `DetermineArchitecture` for `__arm__` builds. It is owned by native Linux threads and consumed by `NativeProcessLinux` for register access, stepping support, and hardware break/watchpoint operations.

## Risks
The code is guarded for ARM-family builds but asserts the target machine is `llvm::Triple::arm`. AArch64-specific kernel behavior is handled by reading full GPR sets instead of `PTRACE_PEEKUSER`, which is slower but more portable. PC writes clear the Thumb bit in a specific existing-thumb-mode case to avoid undefined behavior.

## Test/build signals
Tests should cover GPR/FPR/TLS reads, FPR writes, full register serialization, TLS write rejection, hardware debug register count probing, watchpoint/breakpoint register writes, Thumb-mode PC write behavior, and both `__arm__` and AArch64-host regset paths where applicable.
