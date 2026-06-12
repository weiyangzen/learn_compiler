# Research: sources/linux/arch/sh/include/asm/thread_info.h

## Purpose
Defines the SH low-level per-thread flags, preemption data, and stack-based `thread_info` placement rules.

## Important APIs/Data Structures
- Primary callable routines include `init_thread_xstate`, `current_thread_info`, `set_thread_fault_code`, `get_thread_fault_code`.
- Key data structures or typed layouts include `struct thread_info`.
- Important macros and constants include `__ASM_SH_THREAD_INFO_H`, `FAULT_CODE_WRITE`, `FAULT_CODE_INITIAL`, `FAULT_CODE_ITLB`, `FAULT_CODE_PROT`, `FAULT_CODE_USER`, `THREAD_SHIFT`, `THREAD_SIZE`, ....
- Direct include dependencies visible in the file are `<asm/page.h>`, `<asm/processor.h>`.

## Control Flow
- The file's executable flow is concentrated in `init_thread_xstate`, `current_thread_info`, `set_thread_fault_code`, `get_thread_fault_code`, which are the main entry points other SH code reaches.
- Inline or out-of-line assembly sequences are part of the control path, so register conventions and exception-table annotations matter as much as C structure.

## Dependencies
- Direct include dependencies are `<asm/page.h>`, `<asm/processor.h>`.
- Compile-time behavior is gated by configuration symbols such as `CONFIG_4KSTACKS`, `CONFIG_CPU_HAS_SR_RB`.
- Cross-file linkage is visible through extern declarations like `init_thread_xstate`.

## Integration Points
- This header is part of the public SH architecture include surface that generic kernel subsystems reach once the SH port is enabled.

## Risks
- Core task-state or context-switch mistakes usually manifest as crashes, corrupted register restore, or failures that only show up after interrupts, signals, or scheduling pressure.

## Test/Build Signals
- Build validation includes successful compilation and linkage of entry points such as `init_thread_xstate`, `current_thread_info`, `set_thread_fault_code`, `get_thread_fault_code`.
- File shape signal: this header is 168 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.
