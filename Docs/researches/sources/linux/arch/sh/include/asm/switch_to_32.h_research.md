# Research: sources/linux/arch/sh/include/asm/switch_to_32.h

## Purpose
Implements the SH32 task context switch wrapper and register handoff macros.

## Important APIs/Data Structures
- Primary callable routines include `__switch_to`.
- Important macros and constants include `__ASM_SH_SWITCH_TO_32_H`, `is_dsp_enabled(tsk)`, `__restore_dsp(tsk)`, `__save_dsp(tsk)`, `switch_to(prev, next, last)`.

## Control Flow
- The file's executable flow is concentrated in `__switch_to`, which are the main entry points other SH code reaches.
- Inline or out-of-line assembly sequences are part of the control path, so register conventions and exception-table annotations matter as much as C structure.

## Dependencies
- The file has no direct `#include` lines, so its dependencies are mostly implicit through assembler context, surrounding architecture headers, or external declarations.
- Compile-time behavior is gated by configuration symbols such as `CONFIG_SH_DSP`.

## Integration Points
- This header is part of the public SH architecture include surface that generic kernel subsystems reach once the SH port is enabled.

## Risks
- Core task-state or context-switch mistakes usually manifest as crashes, corrupted register restore, or failures that only show up after interrupts, signals, or scheduling pressure.

## Test/Build Signals
- Build validation includes successful compilation and linkage of entry points such as `__switch_to`.
- File shape signal: this header is 131 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.
