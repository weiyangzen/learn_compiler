# Research: sources/linux/arch/sh/include/asm/processor.h

## Purpose
Acts as the top-level processor descriptor include, selecting the 32-bit SH processor state definitions.

## Important APIs/Data Structures
- Primary callable routines include `default_idle`, `stop_this_cpu`, `cpu_init`, `cpu_probe`, `free_thread_xstate`, `get_unalign_ctl`, `set_unalign_ctl`, `get_cpu_subtype`, ....
- Key data structures or typed layouts include `struct tlb_info`, `struct sh_cpuinfo`, `enum cpu_type`, `enum cpu_family`.
- Important macros and constants include `__ASM_SH_PROCESSOR_H`, `boot_cpu_data`, `current_cpu_data`, `raw_current_cpu_data`, `cpu_sleep()`, `cpu_relax()`, `GET_UNALIGN_CTL(tsk, addr)`, `SET_UNALIGN_CTL(tsk, val)`, ....
- Direct include dependencies visible in the file are `<asm/cpu-features.h>`, `<asm/cache.h>`, `<asm/processor_32.h>`.

## Control Flow
- The file's executable flow is concentrated in `default_idle`, `stop_this_cpu`, `cpu_init`, `cpu_probe`, `free_thread_xstate`, `get_unalign_ctl`, ..., which are the main entry points other SH code reaches.
- Inline or out-of-line assembly sequences are part of the control path, so register conventions and exception-table annotations matter as much as C structure.

## Dependencies
- Direct include dependencies are `<asm/cpu-features.h>`, `<asm/cache.h>`, `<asm/processor_32.h>`.
- Compile-time behavior is gated by configuration symbols such as `CONFIG_CPU_SH2A`, `CONFIG_CPU_SUBTYPE_`, `CONFIG_VSYSCALL`.
- Cross-file linkage is visible through extern declarations like `cpu_init`, `cpu_probe`, `free_thread_xstate`, `get_unalign_ctl`, `set_unalign_ctl`, `instruction_size`, `fake_swapper_regs`, `xstate_size`, ....

## Integration Points
- This header is part of the public SH architecture include surface that generic kernel subsystems reach once the SH port is enabled.

## Risks
- Core task-state or context-switch mistakes usually manifest as crashes, corrupted register restore, or failures that only show up after interrupts, signals, or scheduling pressure.

## Test/Build Signals
- Build validation includes successful compilation and linkage of entry points such as `default_idle`, `stop_this_cpu`, `cpu_init`, `cpu_probe`, `free_thread_xstate`, `get_unalign_ctl`, ....
- File shape signal: this header is 175 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.
