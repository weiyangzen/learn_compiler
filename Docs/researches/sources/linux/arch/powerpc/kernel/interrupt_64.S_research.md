# Research: sources/linux/arch/powerpc/kernel/interrupt_64.S

## Purpose
This file contains the 64-bit PowerPC assembly entry/exit paths for syscalls and interrupt returns. It builds trap frames, sanitizes register state, coordinates soft-masked interrupt restarts, and performs the final `rfscv`/`rfi`/`hrfi` return sequences to user or kernel context.

## Important APIs/data structures
- Syscall entry blocks: `system_call_vectored_common`, `system_call_vectored_sigill`, `system_call_common_real`, `system_call_common`.
- Restart/exit labels: `syscall_restart`, `fast_interrupt_return_srr`, `interrupt_return_srr`, `interrupt_return_hsrr`, `__end_soft_masked`.
- Fork/thread return helpers: `ret_from_fork_scv`, `ret_from_fork`, `ret_from_kernel_user_thread`, `start_kernel_thread`.
- Core macros: `system_call_vectored`, `interrupt_return_macro`, `DEBUG_SRR_VALID`.
- State carriers: PACA save slots (`PACAKSAVE`, `PACA_EXIT_SAVE_R1`, irq soft-mask/irq-happened fields) and trap-frame offsets.

## Control flow
- Syscall entry paths save the user context into the interrupt frame, clear or sanitize volatile registers, mark the PACA soft-mask state as all-disabled, and branch into `system_call_exception`.
- On return, they call `syscall_exit_prepare`, save `r1` into a PACA restart slot, and execute a restart-aware exit sequence that either:
  - restarts through `syscall_exit_restart` if soft-masked interrupts are pending, or
  - restores the saved state and returns to user with either `rfscv` or `rfi`.
- `fast_interrupt_return_srr` is a reduced return helper for cases that have not created extra exit work.
- `interrupt_return_macro` generates both SRR and HSRR return paths. Each variant calls the C-side user or kernel exit-preparation routine, enters a restart section if needed, restores SRR/HSRR registers, clears reservations, restores GPRs/NVGPRs, and issues the final `RFI`/`HRFI`.
- Kernel-return paths additionally support the emulated stack-store case by performing the delayed store after registers are restored enough to make it safe.
- `ret_from_fork*` and kernel-thread helpers run `schedule_tail`, invoke thread entry functions as needed, and then re-use the syscall exit machinery to return as if from a userspace-facing system call.

## Dependencies
- Assembly macros and exception contracts from `asm/head-64.h`, `asm/ppc_asm.h`, `asm/hw_irq.h`, `asm/kup.h`, `asm/ptrace.h`.
- C-side helpers in `interrupt.c` and syscall code: `system_call_exception`, `syscall_exit_prepare`, `syscall_exit_restart`, `interrupt_exit_user_prepare`, `interrupt_exit_kernel_prepare`, restart helpers.
- PACA layout from `asm/asm-offsets.h`.

## Integration points
- This is the assembly half of the interrupt/syscall exit protocol used by `interrupt.c` and `irq_64.c`.
- Integrates with Book3S SCV, standard SC, KUAP, PPR, reservation clearing, and soft-masked interrupt restart tables.
- Supplies canonical return labels used elsewhere in task/fork/wakeup flows.

## Risks
- The restart sections and PACA state machine are delicate; inconsistencies with `interrupt.c` or `irq_64.c` can lose interrupts or mis-return with wrong MSR state.
- Security-oriented register sanitization is interleaved with ABI restoration, so mistakes can leak state or break userspace.
- SRR-valid debug bookkeeping and dual SRR/HSRR support increase complexity on Book3S.

## Test/build signals
- Config variation is large: `CONFIG_PPC_BOOK3S`, `CONFIG_PPC_E500`, `CONFIG_PPC_IRQ_SOFT_MASK_DEBUG`, `CONFIG_INTERRUPT_SANITIZE_REGISTERS`, `CONFIG_PPC64_ELF_ABI_V2`, and more.
- Runtime validation requires working syscalls, interrupts, preemption, fork/clone, kernel threads, and SCV on supported CPUs.
- There are no inline tests; correctness is inferred from whole-system behavior.
