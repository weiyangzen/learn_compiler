# Research: sources/linux/arch/loongarch/kernel/kfpu.c

## Purpose
Provides the non-reentrant kernel FPU critical-section API that saves/restores task FP/SIMD state when kernel code temporarily uses these registers.

## Important APIs/Data Structures
Key entry points: `DEFINE_PER_CPU`, `preempt_disable`, `local_bh_disable`, `preempt_enable`, `local_bh_enable`, `fpregs_lock`, `this_cpu_write`, `_save_lasx`, `_save_lsx`, `_save_fp`. Exported symbols: `kernel_fpu_begin`, `kernel_fpu_end`.

## Control Flow
Main functions in this unit include `DEFINE_PER_CPU`, `preempt_disable`, `local_bh_disable`, `preempt_enable`, `local_bh_enable`, `fpregs_lock`, `this_cpu_write`, `_save_lasx`, `_save_lsx`, `_save_fp`. Initialization hooks visible in-file are `arch_initcall(init_euen_mask);`. `kernel_fpu_begin` disables the relevant preemption/bottom-half path, snapshots current EUEN state, saves task FP/SIMD registers, and zeroes FCSR; `kernel_fpu_end` restores registers and EUEN state before re-enabling the interrupted context. Compile/runtime behavior is partitioned by configuration symbols such as `CONFIG_PREEMPT_RT`, `CONFIG_CPU_HAS_LASX`, `CONFIG_CPU_HAS_LSX`.

## Dependencies
Direct dependencies visible in this file include `linux/cpu.h`, `linux/export.h`, `linux/init.h`, `asm/fpu.h`, `asm/smp.h`. Important configuration gates are `CONFIG_PREEMPT_RT`, `CONFIG_CPU_HAS_LASX`, `CONFIG_CPU_HAS_LSX`.

## Integration Points
Integration is explicit through exported symbols `kernel_fpu_begin`, `kernel_fpu_end`, which other kernel units can bind to directly. The file also hooks into boot through `arch_initcall(init_euen_mask);`. It integrates with perf, scheduler context-switching, and exception handling, where architectural state has to be preserved and attributed to the right task/CPU.

## Risks
FP/SIMD state handling must preserve per-task ownership exactly; missing save/restore steps can corrupt user computations in ways that surface far from the bug. Configuration splits increase review risk because some paths are only compiled or exercised under subsets such as `CONFIG_PREEMPT_RT`, `CONFIG_CPU_HAS_LASX`, `CONFIG_CPU_HAS_LSX`.

## Test/Build Signals
Useful signals are successful compile/link plus subsystem-specific runtime paths exercising the exported hooks. Because the file registers init hooks, boot logs and init sequencing are direct validation points.
