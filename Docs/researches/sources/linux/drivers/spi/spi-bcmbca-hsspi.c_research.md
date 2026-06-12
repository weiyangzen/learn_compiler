# Research: sources/linux/drivers/spi/spi-bcmbca-hsspi.c

## Purpose
This file implements the Broadcom BCA v1.1 High Speed SPI controller driver. It is related to the BCM63xx HSSPI driver but uses a separate `spim-ctrl` register block for chip-select override and provides a simpler direct message transfer path without prepend or dummy-CS strategy selection.

## Important APIs/Data Structures
`struct bcmbca_hsspi` stores completion, bus/message mutexes, platform device, main and PLL clocks, HSSPI MMIO, SPIM control MMIO, FIFO pointer, base speed, CS polarity cache, and wait mode. The driver exposes a sysfs `wait_mode` attribute, SPI callbacks `bcmbca_hsspi_setup` and `bcmbca_hsspi_transfer_one`, and a platform driver matched by `brcm,bcmbca-hsspi-v1.1`.

## Control Flow
Probe gets the IRQ, maps named `hsspi` and `spim-ctrl` resources, enables `hsspi` and optional `pll` clocks, allocates the host, initializes locks and completion, sets SPI capabilities, masks/clears interrupts, records default CS polarity, requests the shared IRQ, enables runtime PM, creates the sysfs group, and registers the controller. Setup programs sample/launch edge, global CS polarity, and SPIM override value for the target CS. Message transfer locks `msg_mutex`, iterates transfers, calls `bcmbca_hsspi_do_txrx`, applies SPI delay and CS-change semantics, updates actual length, then deasserts CS unless requested to keep it active.

## Dependencies
The file depends on Linux clock, platform, interrupt, I/O, mutex, SPI core, SPI memory header availability, OF, delay, DMA mapping header availability, and runtime PM. It requires named platform resources for the HSSPI engine and SPIM control register block.

## Integration Points
Device tree supplies `brcm,bcmbca-hsspi-v1.1`, resource names `hsspi` and `spim-ctrl`, IRQ, clocks, and optional `num-cs`. The SPI core drives message-level transfers and GPIO-style CS semantics are emulated through the SPIM override register, except CS7 is reserved for an internal PCM voice device and skips override changes.

## Risks
Chip select is asserted close to command start using `spim-ctrl`; incorrect override selection or value programming can target the wrong device. CS7 has special handling and may surprise generic clients. The driver lacks the prepend/dummy-CS fallback complexity of BCM63xx HSSPI, so all message sequencing relies on the direct loop and manual CS-change logic. Wait mode defaults to polling, while interrupt mode depends on correct status masking and clearing.

## Test/Build Signals
Build signals include successful compilation of named resource mapping, sysfs attribute creation, PM ops, and shared IRQ handling. Runtime signals include valid HSSPI and SPIM mappings, correct CS override behavior for all usable chip selects, successful polling and interrupt wait modes, dual-bit read/write transfers, accurate `actual_length`, and clean sysfs removal on driver remove.
