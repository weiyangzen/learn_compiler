# Research: sources/linux/drivers/input/serio/apbps2.c

## Purpose
Implements a serio driver for the GRLIB APBPS2 PS/2 controller. It exposes each APBPS2 core as a `SERIO_8042` port using big-endian MMIO accesses.

## Important APIs/Data Structures
`struct apbps2_regs` maps data, status, control, and reload registers. `struct apbps2_priv` stores the serio port and mapped register block. Main callbacks are `apbps2_write()`, `apbps2_open()`, `apbps2_close()`, and interrupt handler `apbps2_isr()`.

## Control Flow
Probe allocates private data, maps MMIO resources, disables interrupts, maps/requests the OF IRQ, reads the `freq` property, programs the reload register, allocates/configures the serio port, registers it, and stores platform data. Open clears status errors, drains stale data with a limit, and enables receiver plus RX interrupt. The ISR loops while data-ready is set, reads data, converts parity/frame bits to serio flags, clears error bits, and forwards bytes. Write waits for transmit FIFO space, writes data, and enables receiver/RX IRQ/transmitter. Close disables controller interrupts.

## Dependencies
Depends on platform/OF APIs, IRQ mapping, big-endian I/O helpers, delay loops, and the serio core. Kconfig requires `OF && HAS_IOMEM` through `CONFIG_SERIO_APBPS2`.

## Integration Points
OF matching uses names `GAISLER_APBPS2` and `01_060`. Registered `SERIO_8042` ports allow standard keyboard/mouse drivers to bind on top of the APBPS2 hardware.

## Risks
IRQ mapping via `irq_of_parse_and_map()` is not checked for zero before request in this snapshot. The `freq` property is required and directly determines reload timing. Write timeout and FIFO drain limits need to match hardware behavior.

## Test/Build Signals
Build signals include `module_platform_driver(apbps2_of_driver)` and `apbps2.o` mapping from `CONFIG_SERIO_APBPS2`. Runtime tests should verify OF binding, reload programming, RX error flag handling, write timeout, open/close interrupt control, and remove-time serio unregister.
