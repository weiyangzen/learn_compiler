# Research: sources/linux/arch/m68k/include/asm/openprom.h

## Purpose
Declares OpenPROM data structures or entry points.

## Important APIs/Data Structures
- Types: `struct linux_dev_v0_funcs`, `struct linux_dev_v2_funcs`, `struct linux_mlist_v0`, `struct linux_mem_v0`, `struct linux_arguments_v0`, `struct linux_bootargs_v2`, `struct linux_romvec`, `struct keybuf`
- Call surface: `int`, `void`, `char`
- Constants/macros: `__SPARC_OPENPROM_H`, `KADB_DEBUGGER_BEGVM`, `LINUX_OPPROM_BEGVM`, `LINUX_OPPROM_ENDVM`, `LINUX_OPPROM_MAGIC`, `PROMDEV_KBD`, `PROMDEV_SCREEN`, `PROMDEV_TTYA`, `PROMDEV_TTYB`, `PROMREG_MAX`

## Control Flow
It then exposes compile-time constants and inline selection logic rather than runtime control flow. Any executable behavior is limited to small inline helpers such as `int`, `void`, `char`.

## Dependencies
- Dependencies are mostly implicit via the build system and compile-time configuration symbols visible in the surrounding arch tree.

## Integration Points
This header is consumed by arch/m68k C or assembly code and by generic kernel subsystems that need an m68k-specific specialization.

## Risks
Because this file is mostly declarative, regressions usually appear indirectly when downstream code compiles against wrong constants, missing declarations, or misselected configuration paths.

## Test/Build Signals
Build signals are downstream compile success for the configurations that include this header. Runtime confidence depends on the subsystem that consumes the exported constants or inline helpers.
