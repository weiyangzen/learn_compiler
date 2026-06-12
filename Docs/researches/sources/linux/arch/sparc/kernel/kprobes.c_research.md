# Research: sources/linux/arch/sparc/kernel/kprobes.c

## Purpose
This file implements sparc64 kprobes and kretprobes. Because SPARC lacks hardware single-step support here, it emulates single-stepping by copying the original instruction, planting breakpoint traps, and reconstructing post-instruction control flow manually.

## Important APIs and Data Structures
- Per-CPU state: `current_kprobe` and `kprobe_ctlblk`.
- Probe lifecycle hooks: `arch_prepare_kprobe()`, `arch_arm_kprobe()`, `arch_disarm_kprobe()`.
- Trap handlers: `kprobe_handler()`, `post_kprobe_handler()`, `kprobe_fault_handler()`, and `kprobe_trap()`.
- Control-flow repair helpers: `prepare_singlestep()`, `relbranch_fixup()`, `retpc_fixup()`, `resume_execution()`.
- Kretprobe support: `arch_prepare_kretprobe()`, trampoline probe, and `arch_trampoline_kprobe()`.
- `trampoline_p` registers a probe on `__kretprobe_trampoline`.

## Control Flow
`arch_prepare_kprobe()` snapshots the target instruction into `ainsn.insn[0]` and seeds `ainsn.insn[1]` with a secondary breakpoint. `arch_arm_kprobe()` replaces the real instruction with `BREAKPOINT_INSTRUCTION`. On the first trap (`DIE_DEBUG`), `kprobe_handler()` disables preemption, records original `tnpc` and interrupt level, runs the optional pre-handler, and redirects `tpc`/`tnpc` to the copied instruction plus follow-up breakpoint.

When the copied instruction finishes and hits the second trap (`DIE_DEBUG_2`), `post_kprobe_handler()` runs the optional post-handler, then `resume_execution()` restores the architectural PCs. Relative branches and return-address-producing instructions are fixed explicitly by `relbranch_fixup()` and `retpc_fixup()` so control returns as if the original instruction had executed in place.

Faults during single-step are handled in `kprobe_fault_handler()`, which rewinds state for retry or consults exception tables when faults happen inside handlers. Kretprobes replace the return PC with `__kretprobe_trampoline`, and `trampoline_probe_handler()` restores the original return target via `__kretprobe_trampoline_handler()`.

## Dependencies
- Generic kprobes/kretprobes infrastructure from `<linux/kprobes.h>`.
- SPARC trap and register definitions from `<asm/signal.h>` and cache flush support.
- Kernel die-notifier path through `notify_die()` and `struct die_args`.
- Exception-table lookup via `search_exception_tables()`.

## Integration Points
- Tied directly to SPARC trap handling: `kprobe_trap()` expects trap levels `0x170` and `0x171`.
- Kretprobe integration depends on the synthetic trampoline symbol emitted in this file.
- Uses generic kprobe registration through `arch_init_kprobes()`.

## Risks
- Correctness depends on manually reconstructing branch and return semantics; uncommon instructions can be easy to mishandle.
- Nested probe reentry is supported but delicate; it relies on saving/restoring per-CPU probe state exactly.
- Probe removal races are explicitly handled, which implies live patching/removal is a real concurrency hazard.

## Test/Build Signals
- `arch_init_kprobes()` registers the trampoline probe during init.
- The file is tightly coupled to `DIE_DEBUG`/`DIE_DEBUG_2` notifier paths and SPARC breakpoint trap numbering.
- Build-time signals are the per-arch kprobe hooks and the `__kprobes` annotations used throughout the file.
