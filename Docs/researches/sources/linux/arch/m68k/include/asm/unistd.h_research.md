# Research: sources/linux/arch/m68k/include/asm/unistd.h

## Purpose
Defines syscall number export layer.

## Important APIs/Data Structures
- Constants/macros: `_ASM_M68K_UNISTD_H_`, `NR_syscalls`, `__ARCH_WANT_NEW_STAT`, `__ARCH_WANT_OLD_READDIR`, `__ARCH_WANT_OLD_STAT`, `__ARCH_WANT_STAT64`, `__ARCH_WANT_SYS_ALARM`, `__ARCH_WANT_SYS_GETHOSTNAME`, `__ARCH_WANT_SYS_IPC`, `__ARCH_WANT_SYS_PAUSE`

## Control Flow
The header first pulls in `uapi/asm/unistd.h` to inherit base types/configuration gates. It then exposes compile-time constants and inline selection logic rather than runtime control flow.

## Dependencies
- Direct includes: `uapi/asm/unistd.h`
- Cross-links to other listed m68k files: `sources/linux/arch/m68k/include/uapi/asm/unistd.h`

## Integration Points
This header is consumed by arch/m68k C or assembly code and by generic kernel subsystems that need an m68k-specific specialization. Within the listed subset, the most immediate neighbors are `unistd.h`.

## Risks
Because this file is mostly declarative, regressions usually appear indirectly when downstream code compiles against wrong constants, missing declarations, or misselected configuration paths.

## Test/Build Signals
Build signals are downstream compile success for the configurations that include this header. Runtime confidence depends on the subsystem that consumes the exported constants or inline helpers.
