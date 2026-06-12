# Research: sources/linux/arch/powerpc/kernel/irq.c

## Purpose
This file provides the generic PowerPC IRQ dispatch and statistics layer shared across many platforms. It initializes IRQ stacks, bridges low-level trap entry to generic IRQ handling, exposes interrupt accounting, and chooses CPUs for IRQ affinity.

## Important APIs/data structures
- Per-CPU stats: `irq_stat`, `ppc_n_lost_interrupts` on PPC32.
- Reporting helpers: `arch_show_interrupts`, `arch_irq_stat_cpu`.
- Main dispatch path: `__do_irq`, `call_do_irq`, `__do_IRQ`, `do_IRQ`.
- Initialization: `alloc_vm_stack`, `vmap_irqstack_init`, `init_IRQ`.
- Stack contexts: `softirq_ctx`, `hardirq_ctx`, and on BookE `critirq_ctx`, `dbgirq_ctx`, `mcheckirq_ctx`.
- Utility exports: `virq_to_hw`, `irq_choose_cpu`.
- Static call hook: `ppc_get_irq`.

## Control flow
- `init_IRQ` optionally vmallocs per-CPU hardirq/softirq stacks, calls the platform `ppc_md.init_IRQ`, and updates the static call target for `ppc_md.get_irq`.
- On interrupt entry, `__do_IRQ` switches to the per-CPU hardirq stack if needed, preserving old regs with `set_irq_regs`.
- `__do_irq` records trace entry, checks for stack overflow, asks the platform PIC for the IRQ number via the static call, optionally hard-enables interrupts for nested perf interrupts, and dispatches the IRQ with `generic_handle_irq` or increments the spurious counter.
- `arch_show_interrupts` and `arch_irq_stat_cpu` aggregate per-CPU counters for `/proc/interrupts` and `/proc/stat`.
- `irq_choose_cpu` picks a hard CPU target, using either round-robin across online CPUs or the first CPU in the supplied mask.

## Dependencies
- Generic Linux IRQ core, cpumask, seq_file, static_call, and vmalloc support.
- Platform hooks in `ppc_md`.
- Architecture-specific trace, stack, and hardware-IRQ helpers.

## Integration points
- Serves as the main mid-layer between assembly exception vectors and generic Linux IRQ handling.
- Uses `ppc_md.get_irq` to abstract platform PIC differences.
- Provides exported helpers used by other PowerPC code and drivers.

## Risks
- IRQ stack switching is architecture-sensitive; frame/stack misuse can corrupt nested interrupts.
- The static call target must be installed correctly or IRQ dispatch will fail outright.
- Hard-enabling interrupts inside dispatch is intentionally conditional and must stay aligned with low-level entry semantics.

## Test/build signals
- Build variation includes `CONFIG_PPC32`, `CONFIG_TAU_INT`, `CONFIG_SOFTIRQ_ON_OWN_STACK`, `CONFIG_VMAP_STACK`, `CONFIG_BOOKE`, `CONFIG_SMP`.
- Runtime signals are normal interrupt delivery, accounting, and per-CPU affinity behavior.
- No file-local tests are present.
