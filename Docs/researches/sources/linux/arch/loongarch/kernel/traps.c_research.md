# Research: sources/linux/arch/loongarch/kernel/traps.c

## Purpose
Owns the LoongArch exception and interrupt trap machinery: exception-vector installation, register/oops reporting, and concrete handlers for arithmetic, alignment, breakpoint, watchpoint, lazy FP/SIMD/LBT enablement, and generic interrupt entry.

## Important APIs/data structures
- `exception_table[]` maps exception codes to handler entry symbols.
- Diagnostic helpers include `show_regs()`, `show_registers()`, `show_stack()`, and `die()`.
- Core trap handlers include `do_fpe`, `do_ade`, `do_ale`, `do_bce`, `do_bp`, `do_watch`, `do_ri`, `do_fpu`, `do_lsx`, `do_lasx`, `do_lbt`, `do_reserved`, and `do_vint`.
- Vector installation helpers are `set_handler()`, `set_merr_handler()`, `configure_exception_vector()`, `per_cpu_trap_init()`, and `trap_init()`.

## Control flow
- Early trap setup programs `EENTRY`, machine-error entry, and TLB refill entry, then copies handler stubs into the per-CPU exception vector area.
- Interrupt entry `do_vint()` switches onto the IRQ stack when necessary and routes into `handle_loongarch_irq()`, which brackets `handle_arch_irq()` with generic IRQ entry/exit bookkeeping.
- Breakpoint handling decodes the break code, first offers it to kgdb/kprobes/uprobes, and otherwise maps known break reasons to BUG handling, SIGFPE, or SIGTRAP.
- Watchpoint handling integrates kgdb, ptrace single-step skip logic, and generic breakpoint/watchpoint handlers before forcing `SIGTRAP`.
- Disabled FP/LSX/LASX/LBT exceptions lazily initialize or restore the owning task’s context and set the corresponding thread flags.
- Fatal kernel exceptions funnel through `die()`, which emits diagnostics, consults notifiers, optionally triggers crash kexec, and either panics or kills the current task.

## Dependencies
- Generic entry, notifier, kgdb, perf software-event, kexec crash, unwind, kprobe/uprobe, and MMU/TLB subsystems.
- FP/LBT context helpers from `process.c`, `signal.c`, and architecture save/restore assembly.

## Integration points
- Central dispatch point for debugging/probing subsystems that multiplex on break/watch exceptions.
- Supplies vector installation primitives used by other early-boot exception setup code.
- Works with crash-kexec so fatal exceptions can transfer control to a dump kernel.

## Risks
- This file sits on the architecture’s most sensitive paths; even small control-flow errors can brick boot or corrupt recovery from user faults.
- Single-step and watchpoint behavior is particularly subtle because it must preserve ll/sc behavior and skip semantics.
- Exception-vector copying assumes handler stub sizes and vector spacing remain consistent.

## Test/build signals
- Boot success, correct interrupt handling, useful oops dumps, working probes/debuggers, and lazy FP/SIMD/LBT first-use behavior are the key runtime signals.
- Many paths are only exercised under faults or debugging workloads, so coverage is inherently scenario-driven.
