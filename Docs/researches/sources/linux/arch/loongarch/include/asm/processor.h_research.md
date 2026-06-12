# Research: sources/linux/arch/loongarch/include/asm/processor.h

## Purpose
Defines task address-space limits, saved thread state, floating-point register containers, and process/thread helpers used by scheduling, signal delivery, ptrace, and VDSO setup on LoongArch.

## Important APIs/Data Structures
Key types: `fpureg`, `loongarch_fpu`, `loongarch_lbt`, `loongarch_vdso_info`, `thread_struct`, `perf_event`, `task_struct`, `idle_boot_override`. Notable macros/constants: `TASK_SIZE`, `TASK_SIZE_MIN`, `STACK_TOP_MAX`, `TASK_IS_32BIT_ADDR`, `TASK_SIZE32`, `TASK_SIZE64`, `TASK_SIZE_OF`, `VDSO_RANDOMIZE_SIZE`, `STACK_TOP`, `TASK_UNMAPPED_BASE`. Key entry points: `stack_top`, `start_thread`, `__get_wchan`.

## Control Flow
Most control flow is inlined or macro-expanded at use sites through `stack_top`, `start_thread`, `__get_wchan`. Behavior changes materially under configuration guards such as `CONFIG_32BIT`, `CONFIG_64BIT`, `CONFIG_CPU_HAS_PREFETCH`.

## Dependencies
Direct dependencies visible in this file include `linux/atomic.h`, `linux/cpumask.h`, `linux/sizes.h`, `asm/cpu.h`, `asm/cpu-info.h`, `asm/hw_breakpoint.h`, `asm/loongarch.h`, `asm/vdso/processor.h`, `uapi/asm/ptrace.h`, `uapi/asm/sigcontext.h`. Important configuration gates are `CONFIG_32BIT`, `CONFIG_64BIT`, `CONFIG_CPU_HAS_PREFETCH`.

## Integration Points
Integration is mainly through nearby architecture code that includes this header or links this object into the LoongArch kernel image.

## Risks
FP/SIMD state handling must preserve per-task ownership exactly; missing save/restore steps can corrupt user computations in ways that surface far from the bug. Configuration splits increase review risk because some paths are only compiled or exercised under subsets such as `CONFIG_32BIT`, `CONFIG_64BIT`, `CONFIG_CPU_HAS_PREFETCH`.

## Test/Build Signals
There is no standalone test target here; the practical signal is whether dependent translation units compile and whether runtime behavior in the consuming subsystem remains correct.
