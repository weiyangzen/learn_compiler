# Research: sources/llvm-project/lldb/source/Plugins/Process/Windows/Common/NativeRegisterContextWindows_arm64.cpp

## Purpose
`NativeRegisterContextWindows_arm64.cpp` implements native ARM64 Windows register access and limited hardware watchpoint support.

## Important APIs/data structures
- The file is compiled only for `__aarch64__` or `_M_ARM64`.
- Register sets include ARM64 GPR aliases (`x`, `w`, `fp`, `lr`, `sp`, `pc`, `cpsr`) and FPR/vector registers (`v`, `s`, `d`, `fpsr`, `fpcr`).
- `RegisterInfoPOSIX_arm64` provides register metadata.
- `NativeRegisterContextWindows_arm64` also derives from `NativeRegisterContextDBReg_arm64` for hardware debug register support.
- `ReadHardwareDebugInfo` and `WriteHardwareDebugRegs` copy watchpoint registers between Windows `CONTEXT` fields `Wvr`/`Wcr` and `m_hwp_regs`.

## Control flow
The ARM64 factory always returns this class. Register reads and writes fetch a Windows `CONTEXT` with control/integer or floating-point flags, then map LLDB register numbers to the relevant `CONTEXT` field. All-register operations copy the full `CONTEXT`. Hardware debug support reads the current debug-register state, updates the inherited DBReg cache, and writes watchpoint registers back when requested.

## Dependencies
The implementation depends on ARM64 register-info and register-enum utilities, `NativeRegisterContextDBReg_arm64`, Win32 ARM64 `CONTEXT` fields, `NativeThreadWindows`, `HostInfo`, `RegisterValue`, and Windows register logging.

## Integration points
`NativeThreadWindows` uses this context for ARM64 targets. `NativeProcessWindows::OnDebugException` uses ARM64-specific exception arguments to identify hardware watchpoint hits through the register-context watchpoint APIs inherited from `NativeRegisterContextDBReg_arm64`.

## Risks
`m_max_hwp_supported` is hard-coded to one based on observed Windows 11 Snapdragon Elite X behavior because Windows lacks a query API here. Only watchpoint registers are written in `WriteHardwareDebugRegs`; breakpoint register support is not handled. Correct alias behavior for `wN` writes zero-extends by overwriting the backing `X` slot with a 32-bit value.

## Test/build signals
ARM64 Windows tests should cover GPR/FPR reads and writes, `x`/`w` alias behavior, all-register save/restore, single-step, and at least one hardware watchpoint. Hardware debug tests should verify graceful behavior when more than one watchpoint is requested.
