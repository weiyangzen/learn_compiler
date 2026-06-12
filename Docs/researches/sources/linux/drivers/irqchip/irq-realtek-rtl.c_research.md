# Research: sources/linux/drivers/irqchip/irq-realtek-rtl.c

## Purpose
This file supports the Realtek RTL interrupt controller, a 32-input cascaded controller that routes SoC interrupt inputs to a parent CPU interrupt line.

## Important APIs/data structures
- `realtek_ictl_base` is the global MMIO base and `irq_lock` serializes mask and routing updates.
- `write_irr()` programs the inverted-numbering interrupt routing registers.
- `intc_map()` installs `realtek_ictl_irq` and routes each mapped input to output line 0.
- `realtek_irq_dispatch()` is the chained parent IRQ handler.

## Control flow
OF init maps registers, disables all inputs, clears all routing entries, obtains the parent IRQ from DT or falls back to MIPS CPU IRQ 2, creates a 32-entry linear domain, and installs the chained handler. Mapping an input sets the IRQ chip/level handler and programs its routing nibble. The chained handler intersects global mask and status registers, reports spurious interrupts if none are pending, and dispatches each set input through the domain.

## Dependencies
The driver depends on OF address/IRQ helpers, chained IRQ handling, raw spinlocks, MIPS CPU interrupt-controller fallback compatible strings, and one-cell IRQ domain translation.

## Integration points
The controller is declared for `realtek,rtl-intc`. It cascades into a parent IRQ, usually described in DT; older systems without parent interrupts are handled with a deprecated fallback to the MIPS CPU interrupt controller.

## Risks
All child IRQs are routed to output value `1`, which corresponds to parent output line 0; this matches known hardware but limits multi-output use. The global MMIO singleton assumes one controller. Fallback parent discovery can fail if the CPU interrupt node compatible changes.

## Test/build signals
Runtime signals include all GIMR bits cleared at init, IRR entries zeroed before mapping, successful parent IRQ chaining, no spurious interrupt messages under normal load, and correct delivery for each enabled input bit.
