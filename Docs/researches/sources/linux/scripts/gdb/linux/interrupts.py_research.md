# Research: sources/linux/scripts/gdb/linux/interrupts.py

## Purpose
`interrupts.py` registers `lx-interruptlist`, a GDB command that prints `/proc/interrupts`-style data from kernel memory, including architecture-specific interrupt statistics.

## Important APIs/data structures
- `irq_desc_type` caches `struct irq_desc`.
- `show_irq_desc()` loads descriptors from the `sparse_irqs` maple tree.
- `x86_show_interrupts()`, `arm_common_show_interrupts()`, and `aarch64_show_interrupts()` add architecture-specific rows.
- It uses `cpus.each_online_cpu()` and `cpus.per_cpu()` for per-CPU counters.

## Control flow
The command computes IRQ number width, prints CPU headers, verifies `sparse_irqs`, iterates all IRQ numbers up to `nr_irqs`, prints visible/actionable descriptors, then appends architecture-specific counters selected by target architecture and config constants.

## Dependencies
It depends on GDB Python, generated `linux.constants`, and sibling `cpus`, `utils`, and `mapletree` modules.

## Integration points
It combines generic IRQ descriptors, per-CPU accounting, and arch-specific counters into a familiar debug view.

## Risks
The action-list traversal contains delicate pointer handling and depends on `struct irqaction` debug type availability. Unsupported architectures raise errors. Maple tree or IRQ descriptor layout changes can break lookup.

## Test/build signals
Signals include output matching `/proc/interrupts` on a live kernel, hidden/empty IRQs omitted, and arch-specific rows appearing only when relevant config symbols are enabled.
