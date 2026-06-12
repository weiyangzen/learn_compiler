# Research: sources/linux/arch/x86/kernel/kgdb.c

## Purpose
This file implements the x86 architecture backend for KGDB. It defines the register mapping exposed to GDB, manages software and hardware breakpoints, integrates with x86 die and NMI notifiers, and handles exception-time transitions into the kernel debugger.

## Important APIs/data structures
- `struct dbg_reg_def_t dbg_reg_def[]`: register name/size/offset map for GDB register access.
- `dbg_get_reg()` / `dbg_set_reg()`: move values between GDB register buffers and `struct pt_regs`.
- `sleeping_thread_to_gdb_regs()`: synthesizes a register set for non-running tasks from `thread_struct`.
- `breakinfo[HBP_NUM]`: hardware breakpoint bookkeeping, including address, length, type, and per-CPU `perf_event` handles.
- Hardware breakpoint helpers: `kgdb_set_hw_break()`, `kgdb_remove_hw_break()`, `kgdb_remove_all_hw_break()`, `kgdb_correct_hw_break()`, `kgdb_disable_hw_debug()`.
- Exception/notifier path: `kgdb_arch_handle_exception()`, `__kgdb_notify()`, `kgdb_notify()`, `kgdb_nmi_handler()`, `kgdb_roundup_cpus()`.
- Breakpoint patching: `kgdb_arch_set_breakpoint()` / `kgdb_arch_remove_breakpoint()`.
- Lifecycle: `kgdb_arch_init()`, `kgdb_arch_late()`, `kgdb_arch_exit()`.

## Control flow
Initialization registers a die notifier plus local and unknown NMI handlers in `kgdb_arch_init()`. Later, `kgdb_arch_late()` pre-allocates disabled hardware breakpoint `perf_event`s for each architectural slot so exception-time activation can avoid sleeping allocations. When a die notifier fires, `__kgdb_notify()` filters out user-mode and irrelevant single-step cases, then hands control to `kgdb_handle_exception()`. SMP roundup uses NMIs via `kgdb_roundup_cpus()`, and the NMI handler routes participating CPUs into the KGDB callback path. Resume/step commands are handled in `kgdb_arch_handle_exception()`, which updates `%ip` and trace flags. Software breakpoints are inserted either with direct nofault copies or `text_poke_kgdb()` if the text mutex is free and all CPUs are stopped.

## Dependencies
- x86 exception and NMI infrastructure: die notifiers, `register_nmi_handler()`, APIC IPIs.
- `perf_event`/hw_breakpoint APIs for hardware watchpoints.
- x86 text patching via `text_poke_kgdb()`.
- Generic KGDB core APIs such as `kgdb_handle_exception()`, `kgdb_hex2long()`, and global state flags.

## Integration points
- Integrates with generic KGDB through `const struct kgdb_arch arch_kgdb_ops`.
- Shares text patching infrastructure with jump labels and kprobes.
- Depends on x86 breakpoint registers and perf hw-breakpoint management for watchpoint semantics.

## Risks
- Breakpoint patching falls back to raw nofault writes if `text_mutex` is locked, which is less synchronized than `text_poke_kgdb()`.
- Early-debug mode and normal `perf_event`-backed mode have different behavior; mismatches between them can be subtle.
- NMI-based CPU roundup is invasive and assumes the system can safely bring other CPUs into the debugger at arbitrary times.
- If hardware breakpoint slot reservation/release fails, breakpoint state can become partially configured and must be retried by the debugger.

## Test/build signals
- Build coverage requires `CONFIG_KGDB` and optional hardware breakpoint support.
- Runtime validation includes successful int3 entry, single-step resume, and hardware watchpoint insertion/removal.
- Boot/runtime logs will report allocation failure of hw breakpoints and notifier registration problems.
