# Research: sources/linux/arch/powerpc/platforms/44x/uic.c

## Purpose
Implements the IBM PowerPC 4xx Universal Interrupt Controller driver, including IRQ domain mapping, mask/ack/type operations, and cascaded UIC support.

## Important APIs/Data Structures
- `struct uic`: per-controller state with DCR base, index, lock, and `irq_domain`.
- IRQ chip methods `uic_unmask_irq()`, `uic_mask_irq()`, `uic_ack_irq()`, `uic_mask_ack_irq()`, `uic_set_irq_type()`.
- `uic_irq_cascade()`: chained handler for secondary UICs.
- Public entry points `uic_init_tree()` and `uic_get_irq()`.

## Control Flow
- `uic_init_tree()` finds the top-level UIC node, initializes it, makes its domain the default, then scans again for secondary UICs and connects them through chained cascade IRQs.
- `uic_init_one()` validates DT properties, allocates state, creates the linear IRQ domain, disables all interrupts, and clears stale status.
- Runtime IRQ delivery uses `uic_get_irq()` for the primary controller or `uic_irq_cascade()` for secondary controllers, with special handling for level-triggered acknowledgement.

## Dependencies
- DCR accessors, IRQ domain/core APIs, OF IRQ parsing, and 4xx interrupt-controller device-tree conventions.

## Integration Points
- Main interrupt controller for many 44x boards.
- Consumed directly by machine descriptors through `init_IRQ = uic_init_tree` and `get_irq = uic_get_irq`.

## Risks
- Correct level-versus-edge handling is subtle; the driver explicitly relies on delayed ack for level interrupts.
- `BUG_ON()` and `panic()` style assumptions make DT correctness mandatory.

## Test/Build Signals
- Build signal is unconditional compilation in 44x support.
- Runtime signals include `UIC<n>` boot logs, proper IRQ domain mapping, and working cascaded interrupt delivery on multi-UIC systems.
