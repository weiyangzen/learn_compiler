# Research: sources/linux/drivers/irqchip/irq-lpc32xx.c

## Purpose
This file implements interrupt controller support for NXP LPC32xx MIC and SIC blocks. The MIC is the primary controller with the architecture IRQ entry point, while SIC instances are cascaded controllers attached to parent MIC lines.

## Important APIs/Data Structures
`struct lpc32xx_irq_chip` stores MMIO base, physical address, and an IRQ domain. `lpc32xx_chip` implements ack, mask, unmask, trigger type configuration, and chip name printing. `lpc32xx_irq_domain_ops` maps 32 hwirqs per controller with twocell translation.

## Control Flow
`lpc32xx_of_ic_init()` allocates and maps one controller, creates a 32-entry linear domain, and either registers `lpc32xx_handle_irq()` as the top-level handler for MIC or chains `lpc32xx_sic_handler()` onto each parent interrupt for SIC. Initialization masks all lines and sets default active-low level behavior. The MIC handler reads `LPC32XX_INTC_STAT` and forwards each pending bit to the MIC domain. The SIC chained handler does the same for its own domain inside chained enter/exit calls. `lpc32xx_irq_set_type()` programs polarity and edge/level registers and switches between edge and level flow handlers.

## Dependencies
It uses OF address/IRQ helpers, irqdomains, chained IRQ helpers, ARM exception entry setup, MMIO accessors, and `seq_file` for chip printing.

## Integration Points
`IRQCHIP_DECLARE` binds `"nxp,lpc3220-mic"` and `"nxp,lpc3220-sic"` to the same initializer. Device tree distinguishes primary and secondary roles by compatible string.

## Risks
The MIC pointer is global, so only one primary controller is expected. Unsupported trigger types fail, and bad SIC parent IRQ descriptions leave children unchained. The domain map defaults to level flow until consumers set a more specific type.

## Test/Build Signals
Signals include MIC top-level dispatch, SIC cascaded dispatch, correct twocell IRQ translation, trigger type register changes, and no unhandled pending bits after mask/ack operations.
