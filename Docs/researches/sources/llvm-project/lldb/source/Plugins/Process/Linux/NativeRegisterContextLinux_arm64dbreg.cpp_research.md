# Research: sources/llvm-project/lldb/source/Plugins/Process/Linux/NativeRegisterContextLinux_arm64dbreg.cpp

## Purpose
This file contains shared AArch64 Linux hardware debug-register helpers used by arm64 register contexts. It isolates the 64-bit `ptrace` hardware breakpoint/watchpoint regset handling so both native arm64 and compatible contexts can use the same kernel ABI path.

## Important APIs/data structures
The file defines `ReadHardwareDebugInfoHelper`, `arm64::ReadHardwareDebugInfo`, and `arm64::WriteHardwareDebugRegs`. The important kernel structure is `user_hwdebug_state`, whose `dbg_info` field reports supported slot count and whose `dbg_regs` array carries address/control pairs. The helper consumes `NativeRegisterContextDBReg::DREG` arrays.

## Control flow
`ReadHardwareDebugInfo` reads `NT_ARM_HW_WATCH` first to discover the maximum watchpoint count and then `NT_ARM_HW_BREAK` for breakpoint count. `WriteHardwareDebugRegs` selects either `NT_ARM_HW_WATCH` or `NT_ARM_HW_BREAK` based on the debug-register type, copies active address/control values into a zeroed `user_hwdebug_state`, computes the iovec length for the supported slot count, and issues `PTRACE_SETREGSET`.

## Dependencies
It depends on `NativeProcessLinux::PtraceWrapper`, `NativeRegisterContextDBReg`, Linux `asm/ptrace.h`, `elf.h`, and `sys/uio.h`. The exported functions live in `lldb_private::process_linux::arm64`.

## Integration points
`NativeRegisterContextLinux_arm64.cpp` calls these helpers from its `ReadHardwareDebugInfo` and `WriteHardwareDebugRegs` overrides. The helpers are also designed for reuse by the 32-bit ARM context when running under a 64-bit lldb-server.

## Risks
Slot counts are masked from `dbg_info`, so incorrect kernel interpretation would lead to truncation or out-of-range writes. The write path assumes the caller has already prepared valid DBReg control encodings. Because this is guarded by arm64 build macros, non-arm64 builds will not exercise it.

## Test/build signals
Hardware breakpoint and watchpoint tests on AArch64 Linux are the primary signal. Build failures usually indicate missing `user_hwdebug_state` or `NT_ARM_HW_*` definitions in system headers.
