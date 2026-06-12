# Research: sources/linux/drivers/spi/spi-ppc4xx.c

## Purpose

This file implements a simple Open Firmware platform SPI controller driver for IBM PPC4xx SPI hardware. It uses the SPI bitbang framework for high-level message sequencing while performing byte-at-a-time hardware transfers through PPC4xx SPI registers and an interrupt completion.

## Important APIs/data structures

- `struct spi_ppc4xx_regs` maps the byte-wide hardware registers: mode, RX data, TX data, command, status, dummy, and clock divisor.
- `struct ppc4xx_spi` is the controller-private state and embeds `struct spi_bitbang` first. It stores completion state, register mapping, IRQ, OPB clock-derived frequency, current TX/RX buffers, transfer length/count, and controller/device pointers.
- `struct spi_ppc4xx_cs` stores per-device mode bits prepared by `spi_ppc4xx_setup()`.
- Main SPI bitbang hooks are `spi_ppc4xx_setup()`, `spi_ppc4xx_setupxfer()`, `spi_ppc4xx_txrx()`, and `spi_ppc4xx_cleanup()`.
- Hardware IRQ handling is in `spi_ppc4xx_int()`, which receives one byte, optionally queues the next byte, and completes the transfer when all bytes are handled.

## Control flow

`spi_ppc4xx_of_probe()` allocates a SPI controller, initializes the embedded bitbang structure, reads the OPB clock-frequency from the `"ibm,opb"` node, maps the controller register resource, requests the IRQ, enables the PPC4xx SPI pinmux through DCR register programming, and starts the bitbang controller with `spi_bitbang_start()`.

`spi_ppc4xx_setup()` validates `max_speed_hz`, allocates per-device controller state, and encodes mode bits for CPOL/CPHA and LSB-first operation. `spi_ppc4xx_setupxfer()` applies the prepared mode and programs the clock divisor from the OPB-derived frequency and requested transfer speed.

`spi_ppc4xx_txrx()` stores the transfer buffer pointers and sends the first byte by writing TXD and setting the STR command bit. The IRQ handler waits for busy to clear if necessary, reads RXD, stores it in the RX buffer, sends the next byte if any remain, and completes `hw->done` after the final byte. The txrx hook returns the number of bytes counted by the IRQ path.

Remove stops bitbang processing, releases the memory region and IRQ, unmaps registers, and puts the controller.

## Dependencies

The driver depends on OF platform registration, OF address/property helpers, PPC DCR accessors, `spi_bitbang`, wait completions, raw byte MMIO helpers (`in_8`, `out_8`), and a device tree with an `"ibm,ppc4xx-spi"` node plus an `"ibm,opb"` clock-frequency provider.

## Integration points

- Registered as a `platform_driver` named `spi_ppc4xx_of`.
- Matched by the OF compatible string `"ibm,ppc4xx-spi"`.
- Integrates with the SPI core through `spi_bitbang_start()` and `spi_bitbang_stop()`.
- Uses GPIO descriptors for chip selects; `num_chipselect` is left at zero so the SPI core can infer available GPIO chip selects.

## Risks

- Transfers are byte-only and interrupt-driven; throughput is limited and depends on reliable IRQ delivery.
- Clock setup reads OPB frequency from a separate compatible node; missing or malformed clock-frequency prevents probe.
- The IRQ handler has a bounded busy wait because hardware timing around BSY and interrupt assertion is not fully documented.
- Manual resource management is used for IRQs, memory regions, and ioremap, so probe failure paths must stay correct.
- Chip-select activity is delegated to bitbang/GPIO behavior, while mode and clock are programmed directly.

## Test/build signals

Build coverage requires PowerPC DCR headers and SPI bitbang support. Probe success emits driver initialization logs after mapping and bitbang start. Runtime validation should include mode setup, valid nonzero max speeds, byte transfer completion from `wait_for_completion()`, and absence of `"busywait: too many loops"` errors.
