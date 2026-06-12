# Research: sources/linux/arch/parisc/kernel/asm-offsets.c

## Purpose
Builds the generated offset constants that PA-RISC assembly sources need in order to address C structures safely.

## Important APIs/Data Structures
Key callable interfaces are `main`. Important macros/constants include `COMPILE_OFFSETS`, `align_frame`.

## Control Flow
The build-time flow is a single `main()` that emits `DEFINE()` records in themed blocks: task and register offsets first, then signal-frame sizes, cache/TLB layout offsets, thread-flag bit positions, page-table geometry, hugepage alignment, and the size of the PDC result buffer. The compiled helper is post-processed into `asm-offsets.h` for assembly consumers.

## Dependencies
Direct dependencies visible in the file include `linux/types.h`, `linux/sched.h`, `linux/thread_info.h`, `linux/ptrace.h`, `linux/hardirq.h`, `linux/kbuild.h`, `linux/pgtable.h`, `asm/assembly.h`, `asm/ptrace.h`, `asm/processor.h`. Those headers provide the register layouts, generic helpers, ABI types, or framework hooks that this file layers PA-RISC behavior on top of.

## Integration Points
Its generated constants feed assembly consumers such as `entry.S`, signal-frame assembly, cache/TLB assembly helpers, and any other PA-RISC `.S` file that needs exact offsets into `task_struct`, `pt_regs`, or PDC-derived structures.

## Risks
Offset-generation bugs are catastrophic because assembly code will still assemble against the wrong numbers. Failures usually surface as broken exception entry, signal return, or context switching rather than as an obvious compile error.

## Test/Build Signals
The primary build signal is successful generation and consumption of `asm-offsets.h` by PA-RISC assembly sources. Runtime confidence is indirect: exception entry, signal return, and context switching must all continue to work.
