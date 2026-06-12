# Research: sources/linux/drivers/irqchip/irq-lan966x-oic.c

## Purpose
This file implements the Microchip LAN966x outbound interrupt controller. It manages 86 interrupt sources split across three 32-bit generic-chip banks and maps sources to one destination parent interrupt.

## Important APIs/Data Structures
`struct lan966x_oic_chip_regs` records per-bank register offsets for enable set/clear, sticky status, active ident, and destination map registers. `struct lan966x_oic_data` stores the MMIO base and parent IRQ. Domain creation uses `irq_domain_info` and `irq_domain_chip_generic_info` with custom chip init/exit hooks.

## Control Flow
Probe maps MMIO, gets the parent IRQ, fills domain host data, and instantiates a managed irqdomain with generic-chip destruction enabled. Domain init installs a chained handler. Each generic chip initializes register offsets, callbacks, and disables all bank interrupts. IRQ startup maps the source to destination, acknowledges sticky state, and unmasks. Shutdown masks and unmaps the source. The chained handler reads active ident registers for banks starting at hwirqs 0, 32, and 64 and dispatches set bits.

## Dependencies
The driver depends on platform resources, module platform driver support, generic irqdomain/generic-chip infrastructure, chained IRQ helpers, and LAN966x OIC register layout.

## Integration Points
The module matches `microchip,lan966x-oic`. Child IRQs are level-high only, with type validation in `lan966x_oic_irq_set_type()`. Managed domain instantiation ties cleanup to the device lifecycle.

## Risks
Only destination 0 map/ident registers are used. The final bank has fewer than 32 valid interrupts because the total is 86, so generic-chip bounds and domain size must prevent invalid hwirqs. Startup/shutdown map changes must be serialized with the generic chip lock.

## Test/Build Signals
Build signals include module, platform, and generic irqdomain support. Runtime signals include successful managed domain instantiation, level-high type acceptance, source map changes on startup/shutdown, and correct dispatch from all three ident banks.
