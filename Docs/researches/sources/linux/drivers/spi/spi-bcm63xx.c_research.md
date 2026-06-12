# Research: sources/linux/drivers/spi/spi-bcm63xx.c

## Purpose
This file implements the legacy Broadcom BCM63xx SPI controller driver for older 6338/6348 and 3368/6358/6262/6368 register layouts. It supports one FIFO-sized combined message at a time, interrupt-driven command completion, simple clock selection from a fixed table, and both platform-id and device-tree matching.

## Important APIs/Data Structures
`struct bcm63xx_spi` stores a completion, MMIO base, IRQ, register-offset table, FIFO size, message-control metadata, TX/RX IO pointers, clock, and platform device. `enum bcm63xx_regs_spi` indexes logical registers into per-core offset tables. SPI callbacks are `bcm63xx_spi_transfer_one` for full message handling and max size callbacks via `bcm63xx_spi_max_length`. Static offset tables describe BCM6348-style and BCM6358-style layouts.

## Control Flow
Probe selects register offsets from OF compatible data or platform id, gets IRQ and `spi` clock, obtains optional reset, allocates the host, maps registers, requests IRQ, configures SPI core limits, enables the clock, resets hardware, clears interrupts, enables runtime PM, and registers the controller. Message transfer scans the SPI message, merges transfers until `cs_change` or message end, verifies FIFO size, matching speeds, and no delays, then configures clock and calls `bcm63xx_txrx_bufs`. That function copies TX data or RX dummy bytes into the message FIFO, programs message type and command, enables CMD_DONE interrupt, waits for completion, and copies RX data back.

## Dependencies
The file depends on Linux clock, completion, delay, interrupt, I/O, module, OF, platform, reset, runtime PM, and SPI core APIs. It uses endian-sensitive 16-bit register writes based on `CONFIG_CPU_BIG_ENDIAN`.

## Integration Points
Device tree compatibles `brcm,bcm6348-spi` and `brcm,bcm6358-spi` select the register layout and optional `num-cs`. Legacy platform ids `bcm6348-spi` and `bcm6358-spi` also work. The SPI core sees an 8-bit-only controller with CPOL/CPHA mode support and maximum transfer/message sizes equal to the hardware FIFO.

## Risks
The controller cannot keep CS asserted after arbitrary transfers, so the driver rejects delays and merges transfers aggressively. Messages larger than FIFO size fail, and all merged transfers must share a speed. The prepend optimization only handles one initial TX segment followed by RX. The read-only path writes dummy bytes because hardware appears to track FIFO writes internally; omitting that would break RX length accounting. Interrupt completion waits only one second and masks all interrupts after each ISR.

## Test/Build Signals
Build signals include both OF and platform-id match tables compiling and endian write helpers resolving. Runtime signals include successful probe on both register layouts, correct fixed clock selector choices, FIFO-limit rejection for oversized messages, CMD_DONE interrupt completion, valid prepend write-then-read behavior, and suspend/resume preserving clock and controller registration.
