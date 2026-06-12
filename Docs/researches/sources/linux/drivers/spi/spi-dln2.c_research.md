# Research: sources/linux/drivers/spi/spi-dln2.c

## Purpose
Implements the SPI host interface for Diolan DLN-2 USB adapter devices exposed through the DLN2 MFD. It translates SPI core operations into DLN2 firmware commands for module enable, chip-select selection, speed/mode/frame-size setup, and read/write transfers.

## Important APIs/Data Structures
`struct dln2_spi` stores the platform device, SPI controller, DLN2 port, shared command buffer, cached bits-per-word, speed, mode, and chip select. Important helpers include `dln2_spi_enable()`, CS selection/enabling helpers, speed/mode/bpw setters, endian conversion helpers, `dln2_spi_rdwr()`, `dln2_spi_prepare_message()`, and `dln2_spi_transfer_one()`.

## Control Flow
Probe allocates a SPI host and transfer buffer, disables the module for setup, queries CS count, speed range, and supported frame sizes from firmware, enables all CS lines, configures SPI callbacks, enables the module, sets runtime autosuspend, and registers the controller. Before each message, it selects the active CS if it changed. Each transfer checks whether speed/mode/bpw changed; if so, it disables the module, programs changed settings, and re-enables it. The transfer is split into chunks of up to 256 bytes, using read, write, or pseudo read-write firmware commands and leaving CS low between chunks or non-final transfers when needed.

## Dependencies
Depends on DLN2 MFD transfer APIs, platform data for the DLN2 port, SPI controller APIs, runtime/system PM, unaligned/endian helpers, and firmware command protocol constants.

## Integration Points
Registers as platform driver `dln2-spi`, normally instantiated by the DLN2 MFD. It exposes firmware-reported chip-select count, frequency limits, and frame-size mask to the SPI core.

## Risks
Firmware response length validation is essential; short replies return `-EPROTO`. Module settings can only be changed while disabled, so failed reconfiguration may leave the module off. Shared command buffer safety relies on SPI core serialization. Suspend resets cached bus state because USB power may disappear.

## Test/Build Signals
Build with MFD_DLN2, PM, and SPI host support. Runtime checks should cover probe queries, all supported bpw values, speed/mode changes, transfers over 256 bytes, RX-only/TX-only/read-write paths, CS hold across chunks, runtime suspend/resume, system suspend/resume, and firmware protocol error handling.
