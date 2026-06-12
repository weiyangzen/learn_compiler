# Research: sources/linux/arch/sh/include/asm/processor_32.h

## Purpose
Defines SH32 task, thread, CPU, and register-frame state together with low-level processor helpers.

## Important APIs/Data Structures
- Primary callable routines include `start_thread`, `show_code`, `show_trace`, `prefetch`, `prefetchw`.
- Key data structures or typed layouts include `struct sh_dsp_struct`, `struct sh_fpu_hard_struct`, `struct sh_fpu_soft_struct`, `union thread_xstate`, `struct thread_struct`.
- Important macros and constants include `__ASM_SH_PROCESSOR_32_H`, `CCN_PVR`, `CCN_CVR`, `CCN_PRR`, `TASK_SIZE`, `STACK_TOP`, `STACK_TOP_MAX`, `TASK_UNMAPPED_BASE`, ....
- Direct include dependencies visible in the file are `<linux/compiler.h>`, `<linux/linkage.h>`, `<asm/page.h>`, `<asm/types.h>`, `<asm/hw_breakpoint.h>`.

## Control Flow
- The file's executable flow is concentrated in `start_thread`, `show_code`, `show_trace`, `prefetch`, `prefetchw`, which are the main entry points other SH code reaches.
- Inline or out-of-line assembly sequences are part of the control path, so register conventions and exception-table annotations matter as much as C structure.

## Dependencies
- Direct include dependencies are `<linux/compiler.h>`, `<linux/linkage.h>`, `<asm/page.h>`, `<asm/types.h>`, `<asm/hw_breakpoint.h>`.
- Compile-time behavior is gated by configuration symbols such as `CONFIG_CPU_SH2A`, `CONFIG_CPU_SH4`, `CONFIG_DUMP_CODE`, `CONFIG_SH_DSP`.
- Cross-file linkage is visible through extern declarations like `start_thread`.

## Integration Points
- This header is part of the public SH architecture include surface that generic kernel subsystems reach once the SH port is enabled.

## Risks
- Core task-state or context-switch mistakes usually manifest as crashes, corrupted register restore, or failures that only show up after interrupts, signals, or scheduling pressure.

## Test/Build Signals
- Build validation includes successful compilation and linkage of entry points such as `start_thread`, `show_code`, `show_trace`, `prefetch`, `prefetchw`.
- File shape signal: this header is 203 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.
