# Research: sources/linux/fs/proc/interrupts.c

## Purpose
Creates `/proc/interrupts`, exposing per-interrupt accounting through the generic interrupt reporting function.

## Important APIs/data structures
`int_seq_ops` is the seq_file iterator for IRQ rows. It uses `irq_get_nr_irqs()` as the upper bound and `show_interrupts()` as the row formatter. `proc_interrupts_init()` registers the file with `proc_create_seq()`.

## Control flow
The seq iterator starts at the requested position if it is within the IRQ count, increments the position in `next`, and stops after the last IRQ number. `show_interrupts()` supplies the actual output for each row. Initialization runs at `fs_initcall` and creates the top-level proc entry.

## Dependencies
Depends on procfs, seq_file, Linux interrupt accounting, and IRQ-number infrastructure.

## Integration points
The file integrates with the IRQ subsystem through `show_interrupts()` rather than calculating statistics itself. It registers a root proc entry consumed by user tools such as interrupt balancers and diagnostics.

## Risks
The iterator includes positions up to `irq_get_nr_irqs()`, so output shape depends on IRQ subsystem semantics. It does not handle registration failure explicitly. Any format contract change is userspace-visible.

## Test/build signals
Build requires procfs and IRQ support. Runtime signals are a readable `/proc/interrupts`, rows matching active IRQ descriptors, stable EOF behavior, and no warnings when IRQ counts change while being read.
