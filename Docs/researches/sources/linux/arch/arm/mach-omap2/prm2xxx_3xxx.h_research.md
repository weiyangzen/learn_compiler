# Research: sources/linux/arch/arm/mach-omap2/prm2xxx_3xxx.h

## Purpose
This header provides inline OMAP2/3 PRM register accessors, exposes shared powerdomain/clockdomain helper prototypes, and defines numerous common PM/RM register offsets for assembly and C users.

## Important APIs/data structures
- Inline accessors: `omap2_prm_read_mod_reg()`, `omap2_prm_write_mod_reg()`, `omap2_prm_rmw_mod_reg_bits()`, `omap2_prm_read_mod_bits_shift()`, `omap2_prm_set_mod_reg_bits()`, and `omap2_prm_clear_mod_reg_bits()`.
- Shared helper prototypes for powerdomain memory/logic state management and wake dependencies.
- Common register offsets such as `PM_WKDEP`, `OMAP3430_PM_PREPWSTST`, `OMAP3_PRM_CLKSRC_CTRL_OFFSET`, and reset/voltage timing registers.

## Control flow
Most runtime register access on OMAP2/3 flows through the inline helpers in this file. SoC-specific PRM backends pass module offsets and register offsets into these helpers to read, write, and modify PRM state.

## Dependencies
- Includes `prcm-common.h`, `prm.h`, `<linux/io.h>`, and `powerdomain.h`.
- Used by OMAP2/3 PRM C files and OMAP3 PM assembly headers.

## Integration points
- `prm2xxx.c` and `prm3xxx.c` depend on the inline helpers for nearly every MMIO operation.
- OMAP3 suspend assembly and PM code reuse many of the common register-offset macros.

## Risks
- The accessors assume `prm_base.va` is initialized and caller-side locking is handled for RMW operations.
- This header mixes C inline helpers with assembly-visible offsets, so accidental misuse across language contexts is possible.

## Test/build signals
- Compile-time signal: central inclusion by OMAP2/3 PRM code.
- Runtime signal: successful register access, wake-dependency changes, and suspend/resume offset consistency.
