# Research: sources/linux/drivers/spi/spi-bcm63xx-hsspi.c

## Purpose
This file implements the Broadcom BCM63xx High Speed SPI controller driver. It supports a 512-byte FIFO command engine, polling or interrupt completion, configurable transfer strategy through sysfs, prepend-mode message coalescing, dummy-chip-select fallback for keeping CS active, dual-bit transfers, and basic `spi-mem` support checks.

## Important APIs/Data Structures
`struct bcm63xx_hsspi` stores completions, bus/message mutexes, platform device, clocks, MMIO base, FIFO pointer, base speed, CS polarity, wait mode, transfer mode, prepend byte count, multidata start offset, and a prepend staging buffer. Sysfs attributes `wait_mode` and `xfer_mode` expose completion and transfer strategy. SPI callbacks include `bcm63xx_hsspi_setup`, `bcm63xx_hsspi_transfer_one`, `max_transfer_size`, `max_message_size`, and memory ops through `bcm63xx_hsspi_mem_ops`.

## Control Flow
Probe maps registers, enables the HSSPI clock and optional PLL, resets hardware, allocates the host and prepend buffer, initializes locks and completion, sets SPI capabilities, masks/clears interrupts, records default CS polarities, requests the IRQ, enables runtime PM, creates the sysfs group, and registers the controller. Message transfer locks `msg_mutex`, tries `bcm63xx_prepare_prepend_transfer` unless dummy-CS mode is forced, then either performs a single prepend transfer or falls back to dummy-CS transfer. The low-level TX/RX path programs profile clock/signal/mode registers, writes opcode and data into FIFO chunks, starts ping-pong command 0, waits by polling or IRQ completion, and copies RX data back.

## Dependencies
The file depends on Linux clock, reset, platform, interrupt, mutex, completion, DMA mapping header availability, SPI and SPI memory APIs, OF, delay, and runtime PM. Register definitions are local to this file.

## Integration Points
Device tree supplies `brcm,bcm6328-hsspi` or `brcm,bcmbca-hsspi-v1.0`, MMIO, IRQ, clocks named `hsspi` and optionally `pll`, reset control, and `num-cs`. The SPI core uses message-level transfer callbacks rather than `transfer_one`. Userspace or tests can adjust `/sys` attributes for wait and transfer mode. The `spi-mem` integration currently delegates support checks to `spi_mem_default_supports_op` rather than implementing custom exec operations.

## Risks
Prepend mode has strict constraints: only leading half-duplex writes, optional single-to-dual transition, no delay or CS change, maximum prepend length 15, and maximum FIFO payload. Dummy-CS mode intentionally manipulates polarities and may reduce speed to 25 MHz in auto mode, so board wiring and CS polarity must be correct. The polling wait has a fixed timeout and interrupt mode depends on clearing stale status. Sysfs can change modes while devices are active, so `msg_mutex` protection is important.

## Test/Build Signals
Build signals include successful compilation of sysfs attributes, PM ops, `spi-mem` ops, and reset/clock paths. Runtime signals include sysfs `wait_mode` and `xfer_mode` reads/writes, successful prependable and non-prependable messages, correct CS behavior across `cs_change` and `cs_off`, timeout-free polling and interrupt completion, and clean suspend/resume clock handling.
