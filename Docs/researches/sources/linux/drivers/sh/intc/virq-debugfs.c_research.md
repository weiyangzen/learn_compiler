# Research: sources/linux/drivers/sh/intc/virq-debugfs.c

## Purpose
Adds optional debugfs visibility for the mapping between Linux IRQ numbers, INTC enum ids, and controller chip names.

## Important APIs/Data Structures
Defines `intc_irq_xlate_show`, `DEFINE_SHOW_ATTRIBUTE(intc_irq_xlate)`, and `intc_irq_xlate_init`.

## Control Flow
At fs init, the file creates `/sys/kernel/debug/intc_irq_xlate`. Reading it prints a header, iterates from IRQ 1 to `irq_get_nr_irqs()`, obtains each translation entry with `intc_irq_xlate_get`, skips unmapped entries, and emits IRQ number, enum id, and chip name.

## Dependencies
Depends on `CONFIG_INTC_MAPPING_DEBUG`, `DEBUG_FS`, seq_file helpers, IRQ core APIs, and translation data maintained by `virq.c` and `core.c`.

## Integration Points
Provides debug-only observability for INTC registration and VIRQ subgroup mapping. It consumes but does not mutate the global translation table.

## Risks
The debugfs file assumes translation entries with a descriptor have valid chip names. It creates the file at debugfs root rather than an architecture-specific directory, as noted by the in-file comment.

## Test/Build Signals
Build with `CONFIG_INTC_MAPPING_DEBUG` and `DEBUG_FS`. Runtime validation is reading `intc_irq_xlate` after INTC registration and checking that physical IRQs and allocated subgroup VIRQs appear with expected enum ids.
