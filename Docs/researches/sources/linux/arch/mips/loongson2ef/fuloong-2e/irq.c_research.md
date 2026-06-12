# Research: sources/linux/arch/mips/loongson2ef/fuloong-2e/irq.c

## Purpose
- Supplies the Fuloong 2E-specific second-stage interrupt dispatch and cascade wiring.

## Important APIs/Data Structures
- `mach_irq_dispatch()` routes CP0 pending bits to the timer, i8259 cascade, or Bonito cascade.
- `mach_init_irq()` initializes CPU, i8259, and Bonito IRQ domains and requests cascade handlers on IP2 and IP5.

## Control Flow
- Dispatch priority is timer on IP7, ignored perf overflow on IP6, i8259 on IP5, Bonito on IP2, otherwise spurious.

## Dependencies
- Builds on the common first-level `plat_irq_dispatch()` and generic helpers like `mips_cpu_irq_init()`, `init_i8259_irqs()`, and `bonito_irq_init()`.

## Integration Points
- This board file plugs into `common/irq.c` through the `mach_irq_dispatch()` and `mach_init_irq()` callbacks.

## Risks
- Incorrect cascade IRQ registration or polarity assumptions would either drop interrupts or cause spurious storms.

## Test/Build Signals
- Timer interrupts, ISA device interrupts, and PCI device interrupts all need to work to validate the routing.
