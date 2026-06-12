# Research: sources/linux/arch/csky/kernel/traps.c

## Purpose
This implementation file provides the traps.c architecture-specific runtime logic for sources/linux/arch/csky/kernel. The visible entry points center on `csky_trap`, `csky_systemcall`, `csky_cmpxchg`, `csky_get_tls`, and `csky_irq` and the file uses local macros such as `DO_ERROR_INFO` to translate Linux core hooks into target-specific behavior.

## Important APIs/Data Structures
Primary callable surface: `csky_trap`, `csky_systemcall`, `csky_cmpxchg`, `csky_get_tls`, `csky_irq`, `csky_pagefault`, `_start_smp_secondary`, `pre_trap_init`, `trap_init`, and `DEFINE_SPINLOCK`. Important types or declarations: `struct pt_regs`, and `struct task_struct`. Important constants/macros: `DO_ERROR_INFO`. Direct dependencies exposed in the file include `linux/cpu.h`, `linux/sched.h`, `linux/signal.h`, `linux/kernel.h`, `linux/mm.h`, `linux/module.h`, `linux/user.h`, `linux/string.h`, `linux/linkage.h`, and `linux/init.h`.

## Control Flow
Control flow is organized around helper-to-entry-point progression: file-local logic prepares architecture state, then externally reachable routines such as `csky_trap`, `csky_systemcall`, `csky_cmpxchg`, `csky_get_tls`, and `csky_irq` validate inputs, invoke lower-level kernel primitives, and finish by updating CPU, tracing, or MM-visible state.

## Dependencies
Header-level dependencies: `linux/cpu.h`, `linux/sched.h`, `linux/signal.h`, `linux/kernel.h`, `linux/mm.h`, `linux/module.h`, `linux/user.h`, `linux/string.h`, `linux/linkage.h`, `linux/init.h`, `linux/ptrace.h`, and `linux/kallsyms.h`. Conditional behavior is gated by `CONFIG_CPU_HAS_FPU`, `CONFIG_CPU_NEED_SOFTALIGN`, `CONFIG_CPU_NO_USER_BKPT`, `CONFIG_KPROBES`, `CONFIG_SMP`, and `CONFIG_UPROBES`.

## Integration Points
`sources/linux/arch/csky/kernel/traps.c` integrates upward with generic kernel subsystems through exported routines such as `csky_trap`, `csky_systemcall`, `csky_cmpxchg`, `csky_get_tls`, `csky_irq`, and `csky_pagefault` and downward with architecture support from `linux/cpu.h`, `linux/sched.h`, `linux/signal.h`, `linux/kernel.h`, `linux/mm.h`, and `linux/module.h`. It is typically selected when the `sources/linux/arch/csky/kernel` subtree is enabled.

## Risks
Architecture code is sensitive to ABI, register, cache, and memory-ordering assumptions; small logic changes can fail only on real hardware or SMP paths. Conditional compilation via `CONFIG_CPU_HAS_FPU`, `CONFIG_CPU_NEED_SOFTALIGN`, `CONFIG_CPU_NO_USER_BKPT`, and `CONFIG_KPROBES` can hide build or runtime regressions in less common configurations. This file touches fault-tolerant copy or user-access style paths, so error handling around inaccessible memory is a concrete correctness risk.

## Test/Build Signals
Build health is signaled first by successful architecture compilation with the relevant config options enabled. Runtime confidence comes from subsystem-specific kernel selftests, boot smoke tests, and architecture exercisers for the touched area. Important coverage should include configurations gated by `CONFIG_CPU_HAS_FPU`, `CONFIG_CPU_NEED_SOFTALIGN`, `CONFIG_CPU_NO_USER_BKPT`, `CONFIG_KPROBES`, and `CONFIG_SMP`.
