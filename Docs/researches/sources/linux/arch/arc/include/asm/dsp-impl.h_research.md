# Research: sources/linux/arch/arc/include/asm/dsp-impl.h

## Purpose
Declares the ARC architecture interface built around `dsp_exist`, `agu_exist`, `DSP_CTRL_DISABLED_ALL`, and `AUX_SAVE_RESTORE`.

## Important APIs/Data Structures
- Inline or declared helpers such as `dsp_exist`, `agu_exist`, and `dsp_config_check`: entry points consumed by ARC low-level code.
- Macros/constants such as `DSP_CTRL_DISABLED_ALL`, `AUX_SAVE_RESTORE`, `DSP_AUX_SAVE_RESTORE`, and `dsp_save_restore`: compile-time contract exported by this header.
- Included headers `asm/dsp.h`, `linux/sched.h`, `asm/asserts.h`, and `asm/switch_to.h`: upstream contracts this header extends or wraps.

## Control Flow
This header is controlled primarily at compile time. Preprocessor conditionals such as `CONFIG_ISA_ARCV2`, `CONFIG_ARC_DSP_KERNEL`, `CONFIG_ARC_DSP_SAVE_RESTORE_REGS`, and `CONFIG_ARC_DSP_AGU_USERSPACE` select which macros, structures, or helper declarations become visible to the including translation unit.

## Dependencies
- Header dependencies: `asm/dsp.h`, `linux/sched.h`, `asm/asserts.h`, and `asm/switch_to.h`.
- Configuration coupling: `CONFIG_ISA_ARCV2`, `CONFIG_ARC_DSP_KERNEL`, `CONFIG_ARC_DSP_SAVE_RESTORE_REGS`, `CONFIG_ARC_DSP_AGU_USERSPACE`, and `CONFIG_ARC_DSP_HANDLED`.

## Integration Points
This header integrates by defining the compile-time contract used by includers through `dsp_exist`, `agu_exist`, `dsp_config_check`, `DSP_CTRL_DISABLED_ALL`, `AUX_SAVE_RESTORE`, and `DSP_AUX_SAVE_RESTORE`.

## Risks
- Header mistakes propagate widely because macros, inline helpers, or structure layouts are compiled into many translation units at once.
- Heavy compile-time branching increases the risk of rarely built configuration combinations drifting out of sync.

## Test/Build Signals
- Compile-time variability is visible through `CONFIG_ISA_ARCV2`, `CONFIG_ARC_DSP_KERNEL`, `CONFIG_ARC_DSP_SAVE_RESTORE_REGS`, `CONFIG_ARC_DSP_AGU_USERSPACE`, and `CONFIG_ARC_DSP_HANDLED`.
- No dedicated self-test lives in this file; practical validation comes from architecture builds, boot coverage, and the subsystem paths that exercise the exported interfaces.
