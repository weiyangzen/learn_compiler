# Research: sources/llvm-project/lldb/source/Plugins/Process/Linux/NativeRegisterContextLinux_loongarch64.cpp

## Purpose
This file implements LLDB's native Linux register context for LoongArch64. It reads and writes GPR, FPR, LSX, LASX, and hardware debug state through Linux regsets.

## Important APIs/data structures
The class implementation provides the standard factory, architecture determination, register-set enumeration, `ReadRegister`, `WriteRegister`, all-register save/restore, cache invalidation, expedited register selection, and hardware-debug read/write overrides. Important data includes `RegisterInfoPOSIX_loongarch64::{GPR,FPR,LSX,LASX}`, validity flags, `loongarch_user_watch_state`, and regset constants `NT_LOONGARCH_LSX`, `NT_LOONGARCH_LASX`, `NT_LOONGARCH_HW_BREAK`, and `NT_LOONGARCH_HW_WATCH`.

## Control flow
The factory creates a `RegisterInfoPOSIX_loongarch64` and a context for `llvm::Triple::loongarch64`. Single-register access classifies registers via `GetRegisterSetFromRegisterIndex`, lazily reads the matching buffer with `ReadRegisterSet`, computes offsets relative to concatenated register areas, and copies bytes in little-endian order. Whole-context access serializes GPR, FPR, LSX, and LASX in a fixed order. Hardware-debug discovery reads watch and break regsets to update supported slot counts, while writes push address/control pairs for the active DBReg arrays.

## Dependencies
Dependencies include `NativeProcessLinux`, `Procfs`, `RegisterInfoPOSIX_loongarch64`, `NativeRegisterContextDBReg_loongarch`, `HostInfo`, Linux `elf.h`, `<asm/ptrace.h>`, and `sys/uio.h`.

## Integration points
`NativeThreadLinux` obtains this context through the architecture factory. The DBReg base class supplies `m_hwp_regs` and `m_hbp_regs`; this file supplies the Linux LoongArch regset transport for those arrays.

## Risks
The implementation currently assumes LSX/LASX support during all-register restore, with a TODO to probe feature existence. Hardware debug state uses a local struct compatible with kernel v2 layout, so kernel-header and kernel-version differences are important. Offset arithmetic must stay synchronized with `RegisterInfoPOSIX_loongarch64`.

## Test/build signals
Build coverage requires a LoongArch64 Linux target. Useful tests include GPR/FPR read-write, LSX/LASX register access, all-register save/restore, and hardware breakpoint/watchpoint tests on kernels with different LoongArch debug slot counts.
