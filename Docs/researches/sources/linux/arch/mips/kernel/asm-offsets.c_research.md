# Research: sources/linux/arch/mips/kernel/asm-offsets.c

## Purpose
Generates the numeric offsets and structure sizes that MIPS assembly code needs in order to access `pt_regs`, task/thread state, MMU structures, suspend state, and optional KVM/CPS data safely.

## Important APIs/Data Structures
Important producer functions are `output_ptreg_defines`, `output_task_defines`, `output_thread_info_defines`, `output_thread_defines`, `output_thread_fpu_defines`, `output_mm_defines`, plus the later signal/PM/KVM/CPS offset emitters. The emitted API is the generated `asm-offsets.h` constants such as `PT_*`, `TI_*`, `THREAD_*`, and `MM_*`.

## Control Flow
During the build, each function emits `DEFINE`, `OFFSET`, `COMMENT`, and `BLANK` records through the kbuild offset-generation mechanism. The compiled output is parsed into assembly-visible constants consumed by hand-written `.S` files.

## Dependencies
Depends on many core kernel and MIPS headers, including scheduler, MM, suspend, ptrace, CPU-info, CPS, and optional KVM support. It is tightly coupled to assembly sources using the generated offsets.

## Integration Points
This file is the contract bridge between C structure layouts and MIPS assembly in exception entry, context switching, suspend/resume, and virtualization paths.

## Risks
Any mismatch between generated offsets and assembly expectations is catastrophic and usually manifests as silent corruption in exception or context-switch code. Optional-feature guards must mirror the assembly consumers exactly.

## Test/Build Signals
Build signal is successful generation of `asm-offsets.h` and downstream assembly compilation. Runtime confidence comes indirectly from correct exception handling, task switching, and suspend/resume behavior.
