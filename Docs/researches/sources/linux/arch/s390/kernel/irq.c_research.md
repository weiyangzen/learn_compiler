# Research: sources/linux/arch/s390/kernel/irq.c

## Purpose
Provides the C-level s390 interrupt-dispatch layer for external, I/O, and thin interrupts, `/proc/interrupts` reporting, and registration of architecture-specific external-interrupt handlers and subclass masks.

## Important APIs/Data Structures
- `DEFINE_PER_CPU_SHARED_ALIGNED(struct irq_stat, irq_stat)`: per-CPU interrupt statistics, exported to other code.
- `do_io_irq()` and `do_ext_irq()`: main architecture interrupt handlers called from `entry.S`.
- `show_interrupts()`: `/proc/interrupts` implementation using `irqclass_main_desc` and `irqclass_sub_desc`.
- External interrupt dispatch structures: `struct ext_int_info`, `ext_int_hash[]`, and `register_external_irq()/unregister_external_irq()`.
- Subclass-mask management: `irq_subclass_register()` and `irq_subclass_unregister()`.

## Control Flow
- `do_io_irq()` and `do_ext_irq()` enter the generic IRQ state machine, update system/idle timers, remember BEAR state for user faults, charge idle time if waking from enabled wait, then dispatch to the relevant generic IRQ number via `do_irq_async()`.
- `do_irq_async()` either calls `do_IRQ()` directly or switches to the async stack before dispatching, avoiding deep interrupt nesting on the current task stack.
- `do_IRQ()` services expired clock-comparator work first, then invokes `generic_handle_irq()`.
- For LPAR I/O interrupts, `do_io_irq()` loops while `tpi` reports more pending interrupts.
- External interrupt registration hashes handlers by code, and `do_ext_interrupt()` walks the bucket to invoke all matching callbacks.
- Subclass registration reference-counts bits and updates the hardware subclass mask only on first registration / last unregister.

## Dependencies
- Depends on generic IRQ core, entry-common helpers, lowcore interrupt fields, async-stack support, vtime/cputime helpers, and s390 hardware interrupt metadata.
- Calls into arch-specific code such as `clock_comparator_work()` and low-level `tpi`.

## Integration Points
- `entry.S` hands `pt_regs` into `do_io_irq()` and `do_ext_irq()`.
- Device drivers and architecture subsystems register external interrupt handlers through the exported APIs.
- `/proc/interrupts` and `/proc/stat` consume the class descriptors defined here.

## Risks
- The async-stack check must stay correct or interrupt nesting can corrupt task stacks.
- Idle wakeup accounting is shared with `idle.c`; losing the `CIF_ENABLED_WAIT` contract would skew timing and PSW cleanup.
- External-interrupt registration uses hash buckets and linked lists; misuse can leak handlers or leave stale pointers visible to interrupt context.

## Test/Build Signals
- Runtime signals include correct `/proc/interrupts` output, stable external-interrupt delivery, and accurate thin/I/O interrupt handling.
- Exported symbols (`irq_stat`, external IRQ registration, subclass APIs) provide strong integration coverage.
- No file-local tests exist; failures usually appear as interrupt loss, misaccounting, or stack problems under load.
