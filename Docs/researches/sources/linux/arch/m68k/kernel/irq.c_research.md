# Research: sources/linux/arch/m68k/kernel/irq.c

## Purpose
This file provides the minimal architecture-side IRQ dispatch hook and the `/proc/interrupts` error-line contribution for m68k.

## Important APIs/data structures
The key symbols are `do_IRQ()`, global `atomic_t irq_err_count`, and `arch_show_interrupts()`. `do_IRQ()` uses `set_irq_regs()`, `irq_enter()`, `generic_handle_irq()`, and `irq_exit()`.

## Control flow
An interrupt stub enters `do_IRQ()` with an IRQ number and saved register frame. The function swaps in the current IRQ register context, marks IRQ entry, dispatches through the generic IRQ core, marks IRQ exit, and restores the previous register pointer. `arch_show_interrupts()` later exposes the spurious interrupt counter.

## Dependencies
It depends on generic interrupt infrastructure from `<linux/interrupt.h>` and `<linux/irq.h>`, per-CPU accounting from `<linux/kernel_stat.h>`, and `struct pt_regs` from `<asm/traps.h>`.

## Integration points
Vector stubs configured by `ints.c` and `vectors.c` eventually land here for normal IRQ dispatch. `handle_badint()` in `ints.c` is the sibling path for unexpected vectors and updates the same `irq_err_count` shown here.

## Risks
This layer is intentionally thin, so bugs usually mean broken register-context tracking or missing IRQ enter/exit accounting. Either would distort tracing, interrupt nesting state, or time accounting.

## Test/build signals
Build success mainly proves API compatibility with generic IRQ helpers. Runtime signals are working device interrupts and an `ERR` line in `/proc/interrupts` that reflects spurious-interrupt activity.
