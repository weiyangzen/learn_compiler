# Research: sources/linux/drivers/mfd/ioc3.c

## Purpose
This PCI MFD driver manages SGI IOC3 multifunction devices. It maps shared IOC3 registers, creates an IRQ domain for internal SIO interrupts, and registers board-dependent child devices such as serial ports, keyboard, Ethernet, one-wire, RTC, and LEDs.

## Important APIs/Data Structures
`struct ioc3_priv_data` stores the IRQ domain, mapped IOC3 registers, PCI device, and chained parent IRQ. Static MFD cells/resources describe UARTs, keyboard, Ethernet/one-wire, M48T35 RTC, DS1685 RTC, and IP30 LEDs. `ioc3_infos` maps PCI subsystem IDs to setup functions.

## Control Flow
Probe enables PCI, sets latency and DMA mask, maps BAR0, stores private data, and calls `ioc3_setup()`. Setup clears interrupts, reads subsystem ID, dispatches to a board setup function, creates IRQ domains as needed, configures serial/one-wire GPIOs, and registers selected MFD cells. Remove disables interrupts, removes children and IRQ domain, unmaps registers, and disables PCI.

## Dependencies
It depends on PCI, MFD core, IRQ domain/chained IRQ APIs, SGI IOC3 register definitions, platform data for SGI one-wire and DS1685 RTC, and architecture PCI bridge mapping.

## Integration Points
Board setup variants define which child devices exist for IP27, IP29, IP30, MENET, MENET4, and fallback CAD DUO configurations. Internal IRQs are routed through a linear domain of 24 hwirqs.

## Risks
Error unwinding manually removes already-added MFD devices and IRQ domains. Some setup paths use extra bridge interrupt pins via `map_irq`, so platform wiring assumptions are critical.

## Test/Build Signals
Runtime signals include PCI SGI IOC3 match, a printed board type, child devices matching the subsystem ID, functional IRQ demuxing, and no spurious interrupt storms.
