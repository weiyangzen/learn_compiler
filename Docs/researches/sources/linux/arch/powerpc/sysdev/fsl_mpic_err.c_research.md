# Research: sources/linux/arch/powerpc/sysdev/fsl_mpic_err.c

## Purpose
Adds support for Freescale MPIC error interrupts, exposing them as Linux IRQs with dedicated mask/unmask handling and a top-level dispatch handler.

## Important APIs/Data Structures
Key functions are `mpic_setup_error_int()`, `mpic_map_error_int()`, and `mpic_err_int_init()`. The IRQ chip `fsl_mpic_err_chip` masks/unmasks through the MPIC error interrupt mask register. The code uses `mpic->err_regs`, `mpic->err_int_vecs[]`, and `mpic->hc_err`.

## Control Flow
Setup maps the MPIC error register block, marks the MPIC with `MPIC_FSL_HAS_EIMR`, and allocates descending hardware vectors for error interrupts. Domain mapping checks whether a given hardware IRQ falls in the error-vector range and, if so, attaches the error IRQ chip with `handle_level_irq`. `mpic_err_int_init()` creates a mapping for the parent error IRQ, masks all error sources, and requests a non-threaded top-level handler. The handler reads EISR/EIMR, ignores empty reports, then iterates asserted bits, dispatching each error vector into the domain and masking a source if generic handling unexpectedly fails.

## Dependencies
Depends on the Freescale MPIC core structures, MMIO access helpers, and generic IRQ domain/dispatch functions.

## Integration Points
Hooks into the main MPIC driver by extending its setup and mapping logic for error sources and by requesting a parent IRQ for aggregated error events.

## Risks
The code assumes a contiguous vector block and a shared aggregated error interrupt. If vector assignment changes elsewhere in MPIC, error mapping can collide. Failure handling masks offending bits permanently, which is safe but can hide recurring hardware issues after the first dispatch failure.

## Test/Build Signals
Built with FSL SoC/MPIC support. Runtime signals include successful mapping of `err_regs`, creation of the parent virq, and proper delivery of domain IRQs for asserted error bits. Explicit logs cover mapping or IRQ-request failures.
