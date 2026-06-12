# Research: sources/linux/arch/arm64/kernel/entry.S

## Purpose
This file is the lowest-level arm64 exception and context-switch assembly. It defines the vector table, register save/restore macros, EL0 trampoline logic for KPTI and Spectre mitigations, return-to-user/kernel paths, task switch assembly, IRQ-stack switching, and SDEI assembly entry/exit.

## Important APIs and Data Structures
- `kernel_ventry`, `kernel_entry`, `kernel_exit`: core macros that allocate `pt_regs`, save GPRs, program transient architectural state, and restore on exit.
- `vectors`: the main exception vector table for EL1t/EL1h/EL0 64-bit/EL0 32-bit.
- `entry_handler` macro: generates the assembly stubs that call C handlers in `entry-common.c`.
- `tramp_vectors`, `tramp_exit`, `tramp_ventry`: EL0 trampoline vectors used when the kernel is unmapped at EL0.
- `apply_ssbd`, `check_mte_async_tcf`, `mte_set_*`, and software PAN helpers `__swpan_*`: mitigation and access-control support integrated directly into entry/exit.
- `cpu_switch_to`, `ret_from_fork`, `call_on_irq_stack`: scheduler and interrupt-stack primitives.
- `__sdei_asm_*`: assembly side of the Software Delegated Exception Interface.

## Control Flow
On exception entry, the selected vector slot executes `kernel_ventry`. That macro reserves `PT_REGS_SIZE`, checks for stack overflow, and either branches to the specific early handler or switches to the overflow stack and ultimately `__bad_stack`. The generated `entry_handler` stubs then run `kernel_entry`, which saves all GPRs, installs metadata for unwinding, switches `sp_el0` to `__entry_task` on EL0 entry, disables single-step for the interrupted task, checks asynchronous MTE faults, installs kernel pointer-auth keys if needed, applies Spectre/SSBD mitigations, and records ELR/SPSR plus syscall metadata.

The C handler in `entry-common.c` runs next. On return, control branches to `ret_to_kernel` or `ret_to_user`, the latter rechecking task flags for single-step and optional stack erasure. `kernel_exit` restores PMR state for pseudo-NMI, undoes software PAN or user TTBR0 state, reinstalls user pointer-auth state and MTE GCR, reapplies SSBD as needed, restores all saved GPRs, and finally executes `eret`. When KPTI is enabled, EL0 exits may route through `tramp_exit` so the kernel can unmap itself again before returning to user mode.

The file also generates alternate vector tables for branch-history mitigation and KPTI trampolines. `tramp_ventry` may execute a branch-history mitigation loop, firmware call, or `clearbhb` sequence, map the kernel page tables, install `vbar_el1`, and `ret` into the full vector slot.

Outside exception handling, `cpu_switch_to` saves/restores callee-saved registers and task stack pointers during context switches, `ret_from_fork` performs `schedule_tail` and transitions new tasks toward user return, and `call_on_irq_stack` runs a handler on the per-CPU IRQ stack. The SDEI assembly paths preserve full register state, switch to dedicated SDEI stacks, hand control to `__sdei_handler()` in `entry-common.c`, and complete via SMC/HVC exit calls.

## Dependencies
- Tight binding to structure offsets from `asm/asm-offsets.h` and `pt_regs` layout expectations used by `entry-common.c`.
- Capability and mitigation decisions from `cpufeature.c` drive alternatives for PAN, KPTI, Spectre, pointer authentication, pseudo-NMI, and MTE.
- Uses assembler helpers for shadow call stack, uaccess TTBR0 switching, branch history mitigation, and SDEI support.
- Depends on `entry-common.c` for the C-level vector handlers named by the generated stubs.

## Integration Points
- Forms the assembly front-end for every exception path summarized in `entry-common.c`.
- Consumed by the scheduler (`cpu_switch_to`, `ret_from_fork`) and generic interrupt path (`call_on_irq_stack`).
- Shares debug/single-step state conventions with `debug-monitors.c`.
- EFI runtime, KPTI, MTE, pointer authentication, and Spectre mitigations all rely on architectural state transitions encoded here.

## Risks
- This is among the most delicate code in the architecture. Offset drift, wrong alternative patching, or incorrect ordering around sysreg writes can break every exception path.
- Many helpers are `noinstr`-equivalent assembly contracts. Adding ordinary instrumentation or memory accesses in the wrong place can recurse or expose the unmapped-kernel window.
- Stack-overflow handling is intentionally destructive for EL0 registers once overflow is detected; debugging those cases requires understanding the special overflow stack path.
- Multiple mitigation layers compose here: KPTI, BHB hardening, SSBD, PAN, MTE, pointer authentication, and pseudo-NMI. Their interactions are a major maintenance risk.

## Test/Build Signals
- Heavy use of `alternative_if`, `alternative_insn`, and config guards means the built binary varies substantially with platform capabilities and kernel config.
- Runtime signals include `panic_bad_stack`, unhandled exception panics from the C handlers, and successful task switching/interrupt handling under mitigation-heavy configurations.
- KPTI, branch-history mitigation, SDEI, shadow call stack, software PAN, MTE, and pointer-auth configs all materially change emitted code.
- There are no unit tests in the file; confidence comes from boot stability, syscall/interrupt correctness, context-switch integrity, and mitigation validation on real hardware.
