# Research: sources/linux/arch/arm64/kernel/entry-common.c

## Purpose
This file is the C half of arm64 exception entry. It receives `pt_regs` from `entry.S`, establishes the correct irq/debug/user/kernel context, dispatches by ESR class, handles syscall-specific FPSIMD/SVE/SME rules, and routes control to the architecture's fault/debug/interrupt handlers.

## Important APIs and Data Structures
- `arm64_enter_from_kernel_mode()`, `arm64_exit_to_kernel_mode()`: irqentry wrappers for EL1 exceptions.
- `arm64_enter_from_user_mode()`, `arm64_exit_to_user_mode()`, and syscall-specific variants: EL0 context tracking, MTE TCO handling, SME transitions, and resume-user-mode coordination.
- `arm64_enter_el1_dbg()` / `arm64_exit_el1_dbg()`: special debug/NMI-style entry wrappers.
- `fpsimd_syscall_enter()` / `fpsimd_syscall_exit()`: syscall ABI handling for SVE/SME live-state cleanup and lazy-save bookkeeping.
- `el1h_64_sync_handler()`, `el1h_64_irq_handler()`, `el0t_64_sync_handler()`, `el0t_32_sync_handler()`: top-level vector handlers called from assembly stubs.
- Numerous `el0_*` and `el1_*` helper functions that decode specific ESR classes into calls like `do_mem_abort()`, `do_breakpoint()`, `do_el0_svc()`, and `do_serror()`.
- `handle_bad_stack()` and `__sdei_handler()`: overflow-stack fatal path and software delegated exception entry.

## Control Flow
Every path begins with a context-specific enter helper. Kernel-mode entry records irqentry state, checks MTE fault status, and suppresses tag-check override. User-mode entry additionally updates context tracking, restartable sequence state, and SME mode. Debug exceptions use a stricter path that disables preemption and enters NMI-style lockdep context.

Synchronous EL1 exceptions go through `el1h_64_sync_handler()`, which switches on `ESR_ELx_EC(esr)` and routes to abort, alignment, undefined-instruction, BTI, GCS, MOPS, breakpoint, single-step, watchpoint, BRK64, or FPAC handlers. Each sub-handler wraps the real fault routine with the appropriate entry/exit discipline. Interrupt and FIQ paths funnel through `el1_interrupt()`, which chooses pseudo-NMI handling when enabled and the interrupted state had IRQs masked.

EL0 synchronous handling is similar but more elaborate. `el0t_64_sync_handler()` distinguishes syscalls, data/instruction aborts, FPSIMD/SVE/SME traps, system instruction traps, alignment faults, BTI/GCS/MOPS, debug exceptions, BRK64, and FPAC. The syscall path is special: it uses the syscall-specific enter/exit wrappers, runs the Cortex-A76 erratum workaround when configured, flushes incompatible live SVE state on entry, calls `do_el0_svc()`, then restores user-mode state. The compat 32-bit path reuses many handlers but dispatches to `do_el0_svc_compat()`, `do_el0_cp15()`, and `do_bkpt32()` for AArch32-specific exceptions.

Error and interrupt paths keep their own context rules. EL0 IRQ/FIQ handling reenables the right context, optionally applies branch predictor hardening for kernel addresses, and wraps generic interrupt handling with `irq_enter_rcu()` / `irq_exit_rcu()`. `handle_bad_stack()` is the terminal path from assembly overflow detection, while `__sdei_handler()` handles delegated exceptions that arrive without ordinary architectural exception-state setup.

## Dependencies
- Tight coupling with `entry.S`, which saves registers and invokes the handler symbols defined here.
- Calls into fault handlers, syscall handlers, debug monitor helpers, FPSIMD/SVE/SME helpers, MTE helpers, branch predictor mitigations, and generic irqentry/context-tracking code.
- Build-time behavior depends on configs such as `CONFIG_ARM64_ERRATUM_1463225`, `CONFIG_COMPAT`, and `CONFIG_ARM_SDE_INTERFACE`.

## Integration Points
- Directly paired with the assembly vector table in `entry.S`.
- Uses debug handlers from `debug-monitors.c`.
- Respects capability decisions from `cpufeature.c` through `system_supports_sve()`, `system_supports_sme()`, pseudo-NMI support, PAN assumptions, and mitigation helpers.
- Exposes `asm_exit_to_user_mode()` for `ret_from_fork` in `entry.S`.
- SDEI assembly entry in `entry.S` hands off to `__sdei_handler()` here.

## Risks
- This is `noinstr` code on the hottest and most fragile paths in the kernel. Calling instrumentable or exception-prone code in the wrong phase can recurse catastrophically.
- The ordering of enter/exit helpers, DAIF restore/mask operations, and debug preemption control is deliberate; small reorderings can break lockdep, RCU, or return-to-user state.
- Syscall entry has ISA-state side effects beyond argument handling: SME streaming mode stop, SVE live-state flush, and lazy-save bookkeeping all need to stay synchronized with the low-level FPSIMD subsystem.
- Compat handling shares many EL0 helpers with native execution, so any native-only assumption about registers or ESR classes can leak into 32-bit paths.

## Test/Build Signals
- `UNHANDLED(...)` macros deliberately panic for unsupported vector/width combinations, giving strong failure signals if control reaches the wrong handler.
- Config gates include `CONFIG_COMPAT`, `CONFIG_ARM64_ERRATUM_1463225`, `CONFIG_ARM_SDE_INTERFACE`, and capability-dependent codepaths for SVE/SME/MTE/pseudo-NMI.
- Runtime signals include fatal unhandled-exception panics, `panic_bad_stack`, and subsystem-specific warnings from delegated handlers.
- There are no selftests in the file; practical validation comes from booting, syscall/interrupt throughput, debug exception handling, and secondary CPU/hotplug correctness.
