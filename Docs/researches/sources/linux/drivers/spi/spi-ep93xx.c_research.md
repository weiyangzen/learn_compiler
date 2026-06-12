# Research: sources/linux/drivers/spi/spi-ep93xx.c

## Purpose
`spi-ep93xx.c` implements a platform SPI controller driver for Cirrus Logic EP93xx SSP/SPI hardware. It supports interrupt-driven PIO transfers and optional DMA transfers, with the SPI core handling messages through `transfer_one`.

## Important APIs/Data Structures
`struct ep93xx_spi` stores the clock, MMIO base, physical SSPDR address, TX/RX progress indexes, software FIFO level, DMA channels, reusable RX/TX scatter-gather tables, and a zero page used as dummy data. Register definitions cover SSP control, data, status, clock prescale, interrupt identification, and interrupt clear registers. Buffer helpers `ep93xx_do_write()` and `ep93xx_do_read()` handle 8-bit and wider transfers.

## Control Flow
Probe allocates a SPI host, installs prepare/unprepare, prepare_message, and transfer_one callbacks, gets the clock, calculates min/max speeds, maps registers, requests the IRQ, tries DMA setup, disables hardware, and registers the controller. `ep93xx_spi_prepare_hardware()` enables the clock and SSP; unprepare disables both. `ep93xx_spi_prepare_message()` flushes stale RX FIFO data and resets the software FIFO level.

For a transfer, `ep93xx_spi_chip_setup()` computes SSPCPSR and CR0 from speed, mode, and bits per word. If RX DMA exists and the transfer is larger than the eight-entry FIFO, DMA descriptors are prepared for RX and TX and completion is based on RX callback. Otherwise PIO primes the TX FIFO, enables RX/TX/overrun interrupts, and the ISR repeatedly drains RX, refills TX, and finalizes the current transfer.

## Dependencies
The driver depends on clocks, platform resources, DMA engine, DMA mapping, scatterlists, IRQ handling, and the SPI core. Device tree matching uses `cirrus,ep9301-spi`.

## Integration Points
The SPI core uses GPIO descriptors for chip select and derives chip-select count from GPIO descriptors by setting `num_chipselect` to zero. DMA channels are requested by the names `"rx"` and `"tx"`. The driver exposes mode bits for CPOL, CPHA, and CS_HIGH, and supports 4 to 16 bits per word.

## Risks
PIO mode manually tracks FIFO fill level to avoid RX overruns, so any mismatch between read/write accounting and hardware status can deadlock or overrun. DMA preparation manually builds page-sized SG entries and uses `virt_to_page()`, which assumes suitable buffers after SPI core mapping expectations. The TX-only path uses a single zero page as dummy RX source, so SG splitting is required. DMA setup failures fall back to PIO except probe deferral.

## Test/Build Signals
Build requires EP93xx platform support plus optional DMA engine. Runtime signals include successful registration, `"DMA setup failed. Falling back to PIO"` only when expected, no receive-overrun warnings, and correct completion of FIFO-sized and larger DMA transfers. Tests should cover 8- and 16-bit words, TX-only, RX-capable full duplex, probe deferral for DMA, and clock divisor boundaries.
