# Research: sources/linux/drivers/gpio/gpio-pxa.c

## Purpose
This driver supports legacy Intel/Marvell PXA and MMP GPIO controllers. It registers one large gpiochip backed by banked MMIO registers, an IRQ domain for GPIO interrupts, direct IRQ handling for GPIO0/GPIO1 when present, muxed IRQ demultiplexing, and syscore suspend/resume.

## Important APIs/Data Structures
`struct pxa_gpio_chip` stores the device, gpiochip, per-bank array, IRQ domain, optional direct IRQs, and optional wake callback. `struct pxa_gpio_bank` stores per-bank register base, IRQ mask, rising/falling edge masks, and PM-saved registers. `struct pxa_gpio_id` encodes SoC type and GPIO count.

## Control Flow
Probe selects platform-data or OF configuration, allocates a legacy IRQ domain, validates direct/mux IRQ resources, maps registers, enables the clock, registers the gpiochip, clears edge-detect registers, requests direct and muxed IRQs, and stores global driver state. GPIO direction may call pinctrl, then updates GPDR with SoC-specific inversion rules. Muxed IRQ handling scans all banks until no pending masked GEDR bits remain.

## Dependencies
The driver depends on platform or OF match data, clocks, IRQ domains, optional pinctrl, syscore ops, and PXA/MMP register definitions from `linux/gpio-pxa.h`.

## Integration Points
It has separate initcall paths for legacy board files and device-tree systems. `pxa_irq_to_gpio()` exposes legacy IRQ-to-GPIO translation through the global IRQ domain. Syscore PM saves/restores bank level, direction, and edge registers.

## Risks
Global state (`pxa_gpio_chip`, `gpio_type`, `irq_base`, `pxa_last_gpio`) implies one active controller model and requires careful init ordering. PXA26x inverted GPIOs and legacy alternate-function occupancy rules complicate direction and IRQ probe handling. Errors from requesting direct IRQs are logged but do not abort probe, so partial interrupt support is possible.

## Test/Build Signals
Build requires PXA/MMP platform headers, GPIO, clock, IRQ domain, and optional OF support. Runtime testing should cover each SoC ID, GPIO direction and set/clear, pinctrl-backed direction, muxed IRQ edge handling, direct GPIO0/GPIO1 IRQs, wake callbacks, and syscore suspend/resume.
