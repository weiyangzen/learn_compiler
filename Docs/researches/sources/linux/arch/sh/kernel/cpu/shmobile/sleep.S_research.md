# Research: sources/linux/arch/sh/kernel/cpu/shmobile/sleep.S

## Purpose
Assembly implementation of the SH Mobile low-power transition and resume path. It is copied into on-chip RAM by pm.c and executes the register-save, MMU/cache, self-refresh, sleep, and restore sequence that cannot safely run from normal RAM.

## Important APIs/Data Structures
- Key entry labels: `sh_mobile_sleep_enter_start`, `sh_mobile_sleep_enter_end`, `sh_mobile_sleep_resume_start`, `sh_mobile_sleep_resume_end`

## Control Flow
The entry blob starting at sh_mobile_sleep_enter_start saves processor state conditionally based on mode bits, disables MMU/cache state as needed, executes the actual sleep/standby instruction path, then branches into the resume half anchored by sh_mobile_sleep_resume_start to restore low registers, special registers, MMU context, and status bits before returning to C code.

## Dependencies
- Included headers indicate dependencies on `linux/sys.h`, `linux/errno.h`, `linux/linkage.h`, `asm/asm-offsets.h`, `asm/suspend.h`.

## Integration Points
Not called directly from generic kernel text; pm.c copies the instruction range identified by the ENTRY symbols into ILRAM/RSMEM and passes mode plus base address into the staged function. The code also expects the sh_sleep_data layout defined by asm/suspend.h and optional board-provided self-refresh snippets inserted by pm.c.

## Risks
Any instruction ordering bug here is catastrophic because it runs while RAM may be in self-refresh and the MMU may be disabled. The fixed offsets, register-save assumptions, and mixed C/assembly contract with pm.c make this one of the highest-risk suspend components in the subset.

## Test/Build Signals
- Build signals are successful assembly of the four marker symbols consumed by pm.c. Runtime signals are suspend/resume survival across the supported mode bits, especially paths involving SUSP_SH_MMU, SUSP_SH_REGS, and self-refresh board hooks.
- Assembly-specific signal: the named ENTRY labels must assemble and link at the expected addresses.
