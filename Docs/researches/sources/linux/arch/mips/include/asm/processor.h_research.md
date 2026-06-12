# Research: sources/linux/arch/mips/include/asm/processor.h

## Purpose
This header defines the MIPS process and thread execution model as seen by the Linux kernel. It covers user address-space sizing, floating-point and DSP save areas, watch registers, optional COP2 state, and the main `thread_struct` persisted across context switches.

## Important APIs/Data Structures
Important data structures are `union fpureg`, `struct mips_fpu_struct`, `struct mips_dsp_state`, `struct mips3264_watch_reg_state`, `union mips_watch_reg_state`, optional Octeon COP2 structures, and `struct thread_struct`. Important constants and helpers include `TASK_SIZE`, `TASK_SIZE32`, `TASK_SIZE64`, `STACK_TOP`, `TASK_UNMAPPED_BASE`, `BUILD_FPR_ACCESS`, `INIT_THREAD`, `task_pt_regs`, `KSTK_EIP`, `KSTK_ESP`, `start_thread`, `flush_thread`, `__get_wchan`, `return_address`, `GET_FP_MODE`, and `SET_FP_MODE`.

## Control Flow
Most logic is compile-time and state-layout oriented. Address-space limits switch between 32-bit and 64-bit modes, and FPU register indexing compensates for endianness through `FPR_IDX`. Thread creation and exec paths eventually feed into `start_thread`, while context-switch code consumes `thread_struct` as the architecture-owned thread state container.

## Dependencies
Dependencies span scheduler and CPU headers, including `linux/threads.h`, `asm/cpu-info.h`, `asm/mipsregs.h`, `asm/dsemul.h`, `asm/prefetch.h`, and `asm/vdso/processor.h`. Many sections are heavily gated by Kconfig options for FP, MSA, MIPS MT FP affinity, Octeon COP2, and 32-bit versus 64-bit execution.

## Integration Points
This header is central to process management on MIPS. The scheduler, signal/ptrace paths, FPU management code, exec code, and stack walkers all depend on the layouts and helper macros defined here.

## Risks
Layout drift is the dominant risk. `thread_struct`, task-stack layout, and `task_pt_regs()` assumptions must stay synchronized with low-level assembly and context-switch code. The many optional substructures also make configuration coverage important.

## Test/Build Signals
Build signals include successful compilation across major configuration families and matching offset generation for low-level assembly users. Runtime signals would include correct exec startup, unwinding, FP state preservation, and task inspection via stack and register helpers.
