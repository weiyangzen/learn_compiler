# Research: sources/linux/arch/m68k/amiga/amiints.c

## Purpose
Implements Amiga-specific top-level interrupt fanout, mapping the custom-chip interrupt request registers onto Linux IRQs and initializing CIA chained handlers.

## Important APIs/Data Structures
Defines `amiga_irq_chip`, handlers `ami_int1`, `ami_int3`, `ami_int4`, `ami_int5`, and `amiga_init_IRQ()`. Uses `amiga_custom.intena/intreq/intreqr`, IRQ constants from `asm/amigaints.h`, and `m68k_setup_irq_controller()`.

## Control Flow
Each autovector chained handler snapshots pending enabled interrupt bits, acknowledges specific sources, and calls `generic_handle_irq()` for the derived Linux IRQs. `amiga_init_IRQ()` registers the core irq_chip, installs the chained handlers on auto-vectors 1/3/4/5, disables PCMCIA interrupts if present, globally clears and enables custom interrupts, then initializes both CIA interrupt domains.

## Dependencies
Depends on Amiga custom-chip register definitions, generic IRQ helpers, PCMCIA/Gayle presence macros, and `cia_init_IRQ()` from `cia.c`.

## Integration Points
Installed by `config_amiga()` as `mach_init_IRQ`. This is the top interrupt gateway for core Amiga devices before per-device drivers receive IRQs.

## Risks
Acknowledgement order matters, especially for serial receive and shared custom interrupt lines. Missing or incorrect masks can lose interrupts or trigger storms. The file assumes exact hardware semantics of `intreqr` and `intenar`.

## Test/Build Signals
Built unconditionally for Amiga. Runtime validation is working custom-chip IRQ delivery, CIA interrupts, and absence of spurious interrupt storms during boot and I/O.
