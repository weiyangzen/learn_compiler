# Research: sources/linux/drivers/spi/spi-xilinx.c

## Purpose
This file implements the host-mode driver for Xilinx OPB/AXI SPI IP. It uses the Linux `spi_bitbang` framework around a real hardware FIFO, supporting platform-data and firmware-described instances.

## Important APIs/Data Structures
`struct xilinx_spi` embeds `struct spi_bitbang` first, then stores a transfer completion, mapped registers, optional IRQ, FIFO and chip-select state, current TX/RX pointers, bytes per word, detected FIFO depth, inactive CS mask, and endian-specific register access callbacks.

Important callbacks are `xilinx_spi_chipselect()`, `xilinx_spi_setup_transfer()`, `xilinx_spi_txrx_bufs()`, `xilinx_spi_irq()`, `xilinx_spi_probe()`, and `xilinx_spi_remove()`. Endian helpers select between little-endian and big-endian MMIO access.

## Control Flow
Probe obtains chip-select count and transfer width from platform data or device properties, validates the chip-select count, allocates a SPI host, configures `spi_bitbang` callbacks, maps registers, detects register endianness by writing/reading the loopback bit, sets the bits-per-word mask, detects FIFO depth by filling until TX full after reset, optionally requests an IRQ, initializes hardware, starts the bitbang controller, and creates platform-data SPI devices when supplied.

Chip select setup tracks inactive CS polarity based on `SPI_CS_HIGH`. Activating a chip select updates CPOL/CPHA/LSB-first/loopback bits in the control register and writes the slave-select register with the selected bit toggled from `cs_inactive`.

Transfers enter `xilinx_spi_txrx_bufs()` with the transmitter inhibited. The driver fills up to the detected FIFO depth, releases inhibit, then either waits for TX-empty interrupt completion or polls the status register. It drains the RX FIFO word-by-word, checks for a stall condition when TX is not empty and RX remains empty, and repeats until all words are transferred. Remove stops bitbang operation and disables IPIF interrupts.

## Dependencies
The driver depends on platform/OF/device-property APIs, optional legacy `xspi_platform_data`, MMIO accessors, optional IRQs, completions, SPI core, `spi_bitbang`, and Xilinx SPI platform declarations from `<linux/spi/xilinx_spi.h>`.

## Integration Points
It binds to `xlnx,axi-quad-spi-1.00.a`, `xlnx,xps-spi-2.00.a`, and `xlnx,xps-spi-2.00.b`, with platform alias `xilinx_spi`. The controller advertises CPOL, CPHA, LSB-first, loopback, and CS-high mode bits. Platform data can force IRQ use and instantiate child SPI devices; firmware properties provide `xlnx,num-ss-bits` and `xlnx,num-transfer-bits`.

## Risks
The hardware clock is not software-programmable here, so requested SPI speeds are not enforced. Transfer length must align with the configured bytes per word because `remaining_words` is computed by division. IRQ mode waits without an explicit timeout, relying on hardware interrupt delivery. FIFO-depth detection writes dummy words after reset and assumes the TX-full status bit behaves as expected. The stall recovery path resets hardware and returns `-EIO`, which can disrupt the active SPI message.

## Test/Build Signals
Build coverage needs `spi_bitbang`, platform, OF/property, and optional IRQ support. Runtime signals include correct endian detection, FIFO-depth detection, controller registration with the expected chip-select count, polling transfers when no IRQ is present, interrupt-driven transfers when IRQ is present or forced, CS polarity behavior for active-high and active-low devices, and no "Detected stall" messages under normal traffic.
