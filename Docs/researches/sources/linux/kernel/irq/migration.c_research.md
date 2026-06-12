# Research: sources/linux/kernel/irq/migration.c

## Purpose
`migration.c` handles pending IRQ affinity moves, especially when moves must be completed while an interrupt is masked or when CPUs are going offline. It provides generic glue around descriptor pending masks and irqchip affinity callbacks.

## Important APIs/Data Structures
- `irq_fixup_move_pending()` cleans pending affinity moves during CPU teardown.
- `irq_force_complete_move()` asks the first irqchip in a hierarchy that supports `irq_force_complete_move()` to complete vector cleanup.
- `irq_move_masked_irq()` applies a pending affinity move while the interrupt is masked.
- `__irq_move_irq()` masks/unmasks around `irq_move_masked_irq()` when needed.
- `irq_can_move_in_process_context()` checks whether the top-level IRQ data can move in process context.
- Key state is held in `desc->pending_mask`, `IRQD_SETAFFINITY_PENDING`, and chip `irq_set_affinity`.

## Control Flow
When an affinity change cannot be immediately programmed, `manage.c` stores the target in `desc->pending_mask` and sets a pending bit. Later, while the interrupt is masked, `irq_move_masked_irq()` clears the pending bit, rejects percpu or empty masks, and calls `irq_do_set_affinity()` if any pending target CPU is online. If the underlying vector manager reports `-EBUSY`, the pending bit is restored for the next interrupt. CPU teardown uses `irq_fixup_move_pending()` to clear impossible moves when the pending mask no longer intersects online CPUs or to force-clear when requested.

## Dependencies
The code depends on descriptor and irq_data helpers from the IRQ core, CPU online masks, `irq_do_set_affinity()` from `manage.c`, hierarchy traversal helpers, and irqchip callbacks for affinity and forced move completion.

## Integration Points
IRQ flow handlers call the move helpers when handling interrupts that were marked for migration. CPU hotplug code uses fixup and forced-completion paths to avoid leaving vector cleanup pinned to a dying CPU. Affinity-setting code in `manage.c` is the producer of pending masks consumed here.

## Risks
`irq_move_masked_irq()` requires `desc->lock` and assumes the caller has masked the interrupt for safe edge-triggered reprogramming. Per-CPU interrupts reaching this path indicate misuse and warn. If pending masks contain only offline CPUs, moves are dropped. If chip affinity callbacks repeatedly return `-EBUSY`, migration can be deferred across multiple interrupts.

## Test/Build Signals
Build coverage is tied to SMP and generic pending IRQ support. Runtime signals include successful IRQ affinity changes during CPU hotplug, no stale pending masks after CPU offline, no warnings for percpu IRQ migration, and correct vector cleanup on architectures with hierarchical irqchips.
