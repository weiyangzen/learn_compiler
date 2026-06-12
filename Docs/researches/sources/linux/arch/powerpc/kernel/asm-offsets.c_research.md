# Research: sources/linux/arch/powerpc/kernel/asm-offsets.c

## Purpose
Generates constant offsets and sizes for PowerPC assembly sources so low-level entry, exception, suspend, KVM, and MMU code can address C structures without duplicating layout knowledge by hand.

## Important APIs/Data Structures
- Key macros: COMPILE_OFFSETS, STACK_PT_REGS_OFFSET(sym,
- Exported declarations: OFFSET(THREAD, task_struct, thread);; OFFSET(MM, task_struct, mm);; OFFSET(TASK_CANARY, task_struct, stack_canary);; OFFSET(PACA_CANARY, paca_struct, canary);; OFFSET(RTAS_SP, thread_struct, rtas_sp);; OFFSET(TASK_STACK, task_struct, stack);; OFFSET(TASK_CPU, task_struct, thread_info.cpu);; OFFSET(TI_livepatch_sp, thread_info, livepatch_sp);
- Main functions: main

## Control Flow
The single `main()` function emits `OFFSET()`, `DEFINE()`, and related records for thread state, pt_regs, PACA data, signal state, MMU bookkeeping, KVM/shared processor state, cacheline-sensitive structures, and many config-dependent fields. The file is executed only as a build-time generator; its output is consumed by the asm-offsets build machinery rather than by the running kernel.

## Dependencies
- Includes: #include <linux/compat.h>, #include <linux/signal.h>, #include <linux/sched.h>, #include <linux/kernel.h>, #include <linux/errno.h>, #include <linux/string.h>, #include <linux/types.h>, #include <linux/mman.h>, #include <linux/mm.h>, #include <linux/suspend.h>
- Notable compile-time symbols: COMPILE_OFFSETS, STACK_PT_REGS_OFFSET(sym,

## Integration Points
Includes a wide cross-section of architecture and generic kernel headers because it needs the definitive C layouts for task, MM, PACA, stack, exception, transactional memory, and virtualization structures. The generated offsets are then included by assembly files such as CPU setup code, entry code, and low-level context management.

## Risks
A missing or stale offset produces assembly that still compiles but reads the wrong field at runtime, making failures hard to diagnose. Config-specific branches are a particular risk because they may only be exercised on one ABI, MMU mode, or virtualization build.

## Test/Build Signals
Primary build signal is successful regeneration of `asm-offsets.h` and clean compilation of dependent assembly. Secondary signals come from booting kernels across 32-bit, 64-bit, Book3S, Book3E, KVM, and suspend-enabled configurations.
