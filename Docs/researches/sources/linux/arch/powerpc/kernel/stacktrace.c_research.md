# Research: sources/linux/arch/powerpc/kernel/stacktrace.c

## Purpose
Implements PowerPC stack unwinding for generic stack traces, reliable stack traces, and cross-CPU backtrace triggering on Book3S64 systems with NMI-IPI support.

## Important APIs/data structures
- `arch_stack_walk()`: best-effort stack walker using frame backchains.
- `arch_stack_walk_reliable()`: stricter unwinder that rejects unreliable frames.
- `arch_trigger_cpumask_backtrace()`: architecture hook for multi-CPU backtrace requests.
- Internal helpers:
  `handle_backtrace_ipi()`, `raise_backtrace_ipi()`.

## Control flow
- `arch_stack_walk()` seeds the walk from pt_regs, current stack frame, or saved kernel stack pointer, then follows PowerPC stack backchains while emitting LR save slots to the consumer callback.
- `arch_stack_walk_reliable()` validates stack bounds, alignment, monotonic upward backchains, absence of exception frames, kernel-text-only return addresses, and absence of rethook trampolines before emitting frames.
- On Book3S64 with NMI-IPI support, `arch_trigger_cpumask_backtrace()` delegates to `nmi_trigger_cpumask_backtrace()`, which uses `raise_backtrace_ipi()`.
- `raise_backtrace_ipi()` sends safe NMI IPIs to remote CPUs; if a CPU does not respond within five seconds, it falls back to inspecting the target CPU’s PACA and saved stack pointer.

## Dependencies
- PowerPC frame layout helpers: `validate_sp()`, `current_stack_frame()`, stack frame constants.
- Kernel text validation and tracing helpers: `__kernel_text_address()`, `ftrace_graph_ret_addr()`, optional `arch_rethook_trampoline`.
- PACA and NMI IPI helpers on PPC64: `paca_ptrs[]`, `smp_send_safe_nmi_ipi()`, `nmi_cpu_backtrace()`.

## Integration points
- Used by generic stacktrace, `show_stack()`, NMI backtrace requests, and debugging code paths.
- Reliable unwinding is important to lockdep, live debugging, and any subsystem that needs trustworthy frame provenance.
- Cross-CPU backtracing depends on the NMI-IPI implementation in `smp.c`.

## Risks
- Best-effort walking trusts saved LR slots and can produce partial or stale traces if the stack is damaged.
- Reliable walking intentionally rejects many valid-but-hard-to-prove cases such as exception frames and rethook trampolines.
- PACA fallback for nonresponsive CPUs may show stale data because the remote CPU may not actually be stopped at the saved frame.

## Test/build signals
- Build signals:
  NMI backtrace support only appears with `CONFIG_PPC_BOOK3S_64 && CONFIG_NMI_IPI`.
- Runtime signals:
  warnings identify CPUs that fail to answer a backtrace IPI and print PACA diagnostics.
- Useful validation:
  current-task stack dumps, inactive-task reliable walks, function-graph tracing interaction, rethook-enabled kernels, and forced multi-CPU backtraces.
