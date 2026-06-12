# Research: sources/linux/drivers/gpu/drm/imx/dc/dc-ic.c

## Purpose
This file implements the i.MX8 DC interrupt controller/steering block, translating hardware user interrupts into a Linux IRQ domain with chained handlers.

## Important APIs/Data Structures
- `struct dc_ic_data`: regmap, AXI clock, parent IRQ array, and IRQ domain.
- `struct dc_ic_entry`: chained-handler context for one IRQ line.
- Register macros for mask, enable, preset, clear, and status registers across two register banks.
- `IRQ_COUNT`, `IRQ_RESERVED`, and `unused_irq` describe supported interrupt lines.

## Control Flow
Probe allocates controller state, maps registers, creates a regmap, gets the AXI clock, validates platform IRQs, enables runtime PM, masks and clears all interrupts, routes interrupts to user mode, creates a linear IRQ domain and generic chips, and installs chained handlers for each non-reserved IRQ. Chained handlers read user status and enable bits, map the hardware IRQ to a virq, and dispatch it. Remove clears chained handlers, removes the domain, and drops runtime PM. Runtime PM toggles the AXI clock.

## Dependencies
- Linux IRQ domain, generic chip, chained IRQ, OF IRQ mapping, platform device, regmap, clocks, and runtime PM.
- `GENERIC_IRQ_CHIP` selected by Kconfig.

## Integration Points
- DC subcomponents request named IRQs that are ultimately provided through this interrupt controller.
- CRTC shadow-load, framecomplete, sequencecomplete, and external-destination IRQs depend on this routing.

## Risks
- Reserved IRQ handling skips index 35, and `unused_irq` masks high unused lines; mismatches can expose invalid interrupts.
- Probe validates `platform_get_irq()` for all non-reserved lines before mapping, so device-tree IRQ list completeness is required.
- Chained handler only dispatches the bit matching its entry; shared status quirks would require broader scanning.

## Test/Build Signals
- Probe failures report register, clock, IRQ, or domain setup issues.
- Runtime display operation validates IRQ routing through CRTC completion and vblank handlers.
