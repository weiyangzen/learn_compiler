# Research: sources/linux/arch/arm/mach-omap1/irq.c

## Purpose
Interrupt-controller implementation for OMAP1 boards. It abstracts the one- or two-level interrupt banks across OMAP1510/310 and OMAP16xx parts, creates Linux IRQ descriptors/domains, and provides the top-level exception handler.

## Important APIs/Data Structures
- `struct omap_irq_bank`: per-bank base address, mapped VA, trigger map, and wake data.
- SoC bank tables `omap1510_irq_banks`, `omap310_irq_banks`, and `omap1610_irq_banks`.
- `domain`: legacy IRQ domain mapping hardware IRQ numbers into Linux descriptors.
- `omap1_handle_irq()`: `__exception_irq_entry` top-half dispatcher.

## Control Flow
- `omap1_init_irq()` selects the bank table for the current CPU, ioremaps all banks, allocates IRQ descriptors, creates the legacy domain, masks/clears all interrupts, programs trigger configuration, allocates generic chips per bank, unmasks the level-2 parent, and installs `omap1_handle_irq()` as the global handler.
- `omap1_handle_irq()` reads pending bits from level 1, resolves whether the interrupt is local or forwarded through level 2, and dispatches it through `generic_handle_domain_irq()`.

## Dependencies
- Depends on `hardware.h`, `common.h`, and `soc.h` for register addresses, machine hooks, and CPU-family checks.
- Uses Linux `irqdomain` and generic-chip infrastructure.

## Integration Points
- Board `MACHINE_START()` descriptors point `.init_irq` at `omap1_init_irq()`.
- GPIO controllers and other peripherals depend on the interrupt numbering established here.

## Risks
- The code assumes bank 1 always exists when clearing pending interrupts and when handling level-2 forwarding; that matches supported SoCs here but is a structural assumption.
- Trigger maps are raw bitfields baked into the bank tables, so mistakes are hard to audit and affect many interrupts at once.
- Early ioremap or descriptor-allocation failure leaves interrupt bring-up incomplete and largely unrecoverable.

## Test/Build Signals
- Build signals include successful compilation against generic-chip and irqdomain APIs.
- Runtime signals are the “Total of X interrupts in Y interrupt banks” log and correct dispatch of both primary and cascaded interrupts.
