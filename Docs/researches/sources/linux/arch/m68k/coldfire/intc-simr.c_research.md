# Research: sources/linux/arch/m68k/coldfire/intc-simr.c

## Purpose
This file provides interrupt-controller support for ColdFire families that use byte-oriented set/clear interrupt mask registers (`SIMR`/`CIMR`) plus Edge Port external interrupts, notably 5208, 5207, and 532x parts.

## Important APIs/Data Structures
- `irq2ebit()`: maps external interrupt vectors to Edge Port bit numbers, with a special 520x layout.
- `intc_irq_mask()` / `intc_irq_unmask()`: write vector numbers into the appropriate `SIMR` or `CIMR` register for controller 0, 1, or 2.
- `intc_irq_startup()`: enables Edge Port input routing and writes a default priority value `5` into the selected ICR slot.
- `intc_irq_set_type()`: configures Edge Port trigger mode and swaps to `handle_edge_irq` when needed.
- `intc_irq_chip` and `intc_irq_chip_edge_port`: ordinary versus external-line chips.
- `init_IRQ()`: masks all controller banks and registers the chips/handlers.

## Control Flow
Initialization masks every available controller bank, computes how many vectors exist from the presence of controller 1 and 2, and installs chips for the active range. On first startup of an IRQ, `intc_irq_startup()` configures any external line as an input interrupt source, assigns the fixed priority value, and unmasks it. Runtime mask/unmask operations are byte writes containing the vector offset, which is the controller's command-based interface.

## Dependencies
The implementation depends on ColdFire register macros for up to three interrupt blocks and on Edge Port registers when external interrupts are present. The 520x special case changes the external-interrupt bit mapping.

## Integration Points
This file is selected by the Makefile for 520x, 53xx, and 5441x-class systems that use the command-register style INTC. It works together with those BSP files and the generic IRQ core.

## Risks
Because masking and unmasking are command writes rather than direct bitfield updates, the code assumes vector numbering and controller-bank boundaries are exact. The 520x external mapping is a special case; using the wrong mapping would break only some external lines, making failures subtle.

## Test/Build Signals
- Built for the SIMR/CIMR-based ColdFire families.
- Runtime success means timer, UART, and Edge Port interrupts all arrive and can be reconfigured for trigger type.
- No direct tests are included.
