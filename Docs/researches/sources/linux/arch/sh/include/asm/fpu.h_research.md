# Research: sources/linux/arch/sh/include/asm/fpu.h

## Purpose
Declares FPU save/restore state and helper entry points that lazily manage SH floating-point context.

## Important APIs/Data Structures
- Primary callable routines include `save_fpu`, `restore_fpu`, `fpu_state_restore`, `__fpu_state_restore`, `do_fpu_inst`, `init_fpu`, `float_raise`, `float_rounding_mode`, ....
- Important macros and constants include `__ASM_SH_FPU_H`, `save_fpu(tsk)`, `restore_fpu(tsk)`, `release_fpu(regs)`, `grab_fpu(regs)`, `fpu_state_restore(regs)`, `__fpu_state_restore(regs)`.
- Direct include dependencies visible in the file are `<asm/ptrace.h>`.

## Control Flow
- The file's executable flow is concentrated in `save_fpu`, `restore_fpu`, `fpu_state_restore`, `__fpu_state_restore`, `do_fpu_inst`, `init_fpu`, ..., which are the main entry points other SH code reaches.

## Dependencies
- Direct include dependencies are `<asm/ptrace.h>`.
- Compile-time behavior is gated by configuration symbols such as `CONFIG_SH_FPU`.
- Cross-file linkage is visible through extern declarations like `save_fpu`, `restore_fpu`, `fpu_state_restore`, `__fpu_state_restore`, `do_fpu_inst`, `init_fpu`.

## Integration Points
- This header is part of the public SH architecture include surface that generic kernel subsystems reach once the SH port is enabled.

## Risks
- Core task-state or context-switch mistakes usually manifest as crashes, corrupted register restore, or failures that only show up after interrupts, signals, or scheduling pressure.

## Test/Build Signals
- Build validation includes successful compilation and linkage of entry points such as `save_fpu`, `restore_fpu`, `fpu_state_restore`, `__fpu_state_restore`, `do_fpu_inst`, `init_fpu`, ....
- File shape signal: this header is 72 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.
