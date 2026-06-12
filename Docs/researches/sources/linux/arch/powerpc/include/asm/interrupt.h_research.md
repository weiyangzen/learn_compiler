# Research: sources/linux/arch/powerpc/include/asm/interrupt.h

## Purpose
Defines interrupt-vector constants and supplies the high-level inline preparation logic used on interrupt entry and asynchronous interrupt exit. It is the bridge between raw exception vectors and the generic kernel interrupt/context-tracking machinery.

## Important APIs/Data Structures
- `INTERRUPT_*` constants enumerate trap vector offsets across BookE, BookS, 4xx, 8xx, and 603 families.
- PPC64 helpers include `is_implicit_soft_masked()`, `search_kernel_restart_table()`, and `srr_regs_clobbered()`.
- Entry/exit helpers include `nap_adjust_return()`, `booke_restore_dbcr0()`, `interrupt_enter_prepare()`, `interrupt_async_enter_prepare()`, and `interrupt_async_exit_prepare()`.
- `struct interrupt_nmi_state` snapshots NMI-sensitive state across special paths.

## Control Flow
- Synchronous and asynchronous entry paths first reconcile soft-masked vs hardware IRQ state, enable `RI` as needed, and mark hard IRQs off for tracing.
- User-mode entries lock KUAP, exit context tracking, and account user/stolen time.
- Kernel-mode entries save and lock KUAP state, then assert soft-mask invariants where enabled.
- Asynchronous entry additionally forces `PACA_IRQ_HARD_DIS`, possibly restores runlatch state, and calls `irq_enter()`.
- Asynchronous exit adjusts nap return addresses before `irq_exit()` and later return preparation.

## Dependencies
- Depends on context tracking, hardirq accounting, firmware hooks, ftrace, kprobes, runlatch, KUAP, and PPC64 PACA soft-mask machinery.

## Integration Points
- Called from low-level exception entry assembly and architecture interrupt handlers.
- Interacts closely with `hw_irq.h`, tracing, context tracking, idle/nap code, and BookE debug-register restoration.

## Risks
- This is central exception-entry logic; ordering bugs can corrupt return state, tracing state, or KUAP protection.
- The user/kernel split and async/sync split each have different invariants, which makes maintenance subtle.

## Test/Build Signals
- Build coverage spans many PPC subarchitectures and debug options.
- Runtime validation needs interrupt nesting, user-to-kernel interrupts, idle-nap wakeups, KUAP behavior, and tracing enabled.
