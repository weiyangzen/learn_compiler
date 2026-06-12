# Research: sources/linux/arch/m68k/kernel/ints.c

## Purpose
This file provides the shared interrupt-controller glue for m68k auto-vectored and user-vectored interrupts. It bridges generic Linux IRQ registration with the m68k vector table.

## Important APIs/data structures
Important objects are `auto_irq_chip`, `user_irq_chip`, `m68k_first_user_vec`, and the exported helpers `init_IRQ()`, `m68k_setup_auto_interrupt()`, `m68k_setup_user_interrupt()`, `m68k_setup_irq_controller()`, `m68k_irq_startup_irq()`, `m68k_irq_startup()`, `m68k_irq_shutdown()`, `irq_canonicalize()`, and `handle_badint()`. It patches `vectors[]` entries using `auto_inthandler`, `user_inthandler`, and `bad_inthandler`.

## Control flow
`init_IRQ()` installs simple handlers for auto IRQ 1-7 and then delegates platform-specific setup to `mach_init_IRQ()`. Auto and user vector setup functions patch fixup slots in early code and flush the I-cache so new interrupt stubs become executable. Startup/shutdown callbacks update the live exception vector table when an IRQ becomes active or inactive.

## Dependencies
It depends on generic IRQ core APIs (`irq_set_chip*`, `handle_simple_irq`) plus m68k trap/vector state from `asm/irq.h`, `asm/traps.h`, `asm/machdep.h`, `asm/cacheflush.h`, and `vectors[]`.

## Integration points
`irq.c` handles generic dispatch after vectors land here. `vectors.c` owns the vector table itself. Machine code in `head.S` and platform `mach_init_IRQ()` implementations rely on these helpers to expose hardware interrupts to Linux.

## Risks
The vector arithmetic for user interrupts is easy to misconfigure. A bad fixup, wrong first-vector value, or missing I-cache flush can route interrupts to stale stubs or `bad_inthandler`.

## Test/build signals
Build-time signals include the optional `CONFIG_Q40` IRQ canonicalization path and the external fixup symbols from assembly. Runtime validation is correct interrupt registration, delivery, and `irq_err_count` staying low.
