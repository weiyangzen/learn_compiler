# Research: sources/linux/arch/powerpc/kernel/interrupt.c

## Purpose
This file implements the C-side interrupt/syscall exit preparation paths for PowerPC. It reconciles soft/hard interrupt state, restores user or kernel execution context, handles deferred work, and normalizes debug/KUAP/TM state before low-level assembly return code completes the final register restore.

## Important APIs/data structures
- Exit-state helpers: `prep_irq_for_enabled_exit`, `check_return_regs_valid`, `interrupt_exit_user_prepare_main`.
- Public exit hooks: `syscall_exit_prepare`, `syscall_exit_restart`, `interrupt_exit_user_prepare`, `interrupt_exit_kernel_prepare`, `interrupt_exit_user_restart`, `interrupt_exit_kernel_restart`.
- Debug support: `booke_load_dbcr0`, `global_dbcr0`.
- Static keys: `sk_dynamic_irqentry_exit_cond_resched`, `interrupt_exit_not_reentrant`.
- Key data path: `struct pt_regs`, thread flags, PACA state, KUAP state, transactional-memory restore state.

## Control flow
- `syscall_exit_prepare` records the syscall result, handles restartable-sequence bookkeeping, translates negative errno returns for non-SCV syscalls, services per-syscall tracing flags, disables local IRQs, and then calls `interrupt_exit_user_prepare_main`.
- `interrupt_exit_user_prepare_main` loops until all user-return work is drained: reschedule requests, signal delivery, tracing callbacks, transactional-memory restore, math-state restore, and return-register validity checks.
- Before returning to assembly, it transitions context tracking, reconciles interrupt state via `prep_irq_for_enabled_exit`, loads Book-E debug state if required, accounts CPU time, and restores KUAP user access.
- `interrupt_exit_user_prepare` and `interrupt_exit_user_restart` are wrappers for the initial and restarted user-return paths.
- `interrupt_exit_kernel_prepare` handles kernel-context returns, including unrecoverable exceptions, preemption, lazy soft-interrupt replay restarts, stack-store emulation bookkeeping, TM scratch state, and KUAP kernel restore.
- The restart helpers re-establish the expected hard-disabled/soft-disabled entry state so assembly restart sections can call back into the same preparation logic safely.

## Dependencies
- Interrupt/regs helpers from `asm/interrupt.h`, `asm/hw_irq.h`, `asm/ptrace.h`.
- Scheduler, signal, rseq, and context-tracking subsystems.
- KUAP/KUEP support from `asm/kup.h`.
- Optional transactional-memory and Book3S64 debug infrastructure.

## Integration points
- Called directly from low-level return paths in `interrupt_64.S` and related assembly.
- Bridges trap/syscall entry code with generic scheduler, signal, tracing, preemption, and protection-state machinery.
- Validates and repairs SRR/HSRR state observed by low-level exception return.

## Risks
- This code is on every syscall/interrupt return path; subtle ordering bugs affect core kernel stability.
- Restart logic for pending soft-masked interrupts and alternate return paths is intricate and tightly coupled to assembly restart sections.
- Feature-dependent behavior around KUAP, Book3S64 debug state, and transactional memory increases configuration sensitivity.

## Test/build signals
- Major build splits include `CONFIG_PPC64`, `CONFIG_PPC_BOOK3S_64`, `CONFIG_PPC_TRANSACTIONAL_MEM`, `CONFIG_PREEMPT_DYNAMIC`, and debug-reg configs.
- Runtime signals are correct syscall returns, signal delivery, preemption, and stable interrupt return under stress.
- No file-local tests exist; this relies on broad architecture runtime coverage.
