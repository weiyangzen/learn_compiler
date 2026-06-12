# Research: sources/linux/drivers/mtd/devices/mtd_dataflash.c

## Purpose
This SPI driver exposes Atmel AT45 DataFlash chips as MTD devices. It supports legacy status-byte detection, newer JEDEC ID detection, page/block erase, continuous reads, page-buffered writes, optional write verification, OTP access, platform partitions, and OF/SPI device binding.

## Important APIs/Data Structures
- `struct dataflash` stores command scratch space, page geometry, SPI device, lock, and embedded `mtd_info`.
- MTD callbacks: `dataflash_erase()`, `dataflash_read()`, and `dataflash_write()`.
- Status helpers: `dataflash_status()` and `dataflash_waitready()`.
- OTP helpers under `CONFIG_MTD_DATAFLASH_OTP`, including `otp_read()` and `dataflash_write_user_otp()`.
- `struct flash_info` and `dataflash_data[]` map JEDEC IDs to names, page counts, page sizes, offsets, and feature flags.

## Control Flow
`dataflash_probe()` first attempts `OP_READ_ID` and looks up the JEDEC/extended ID. If that fails with no Atmel ID, it falls back to legacy density bits from the status register. Successful detection calls `add_dataflash_otp()` or `add_dataflash()`, which fills the MTD geometry and registers partitions. Reads build a two-transfer SPI message with an 8-byte command/dummy phase. Writes loop over page boundaries, optionally transfer a partial page to buffer 1, program via buffer 1, wait until ready, and optionally compare. Erase validates page alignment and loops over page or 8-page block erase commands.

## Dependencies
- SPI core, `spi_message`, `spi_transfer`, and `spi_driver`.
- MTD core and partition registration.
- Optional flash platform data and OF match data.
- DataFlash opcode semantics for buffer, page, status, ID, security, and OTP operations.

## Integration Points
- Binds to SPI IDs `at45` and `dataflash`, plus OF compatibles `atmel,at45` and `atmel,dataflash`.
- Uses `flash_platform_data` for name and static partitions when present.
- Registers an `MTD_DATAFLASH` device and sets the SPI device drvdata to the allocated `struct dataflash`.

## Risks
- Write error handling is acknowledged as incomplete in comments; failures after partial progress can leave pages in intermediate states.
- The read path logs command bytes before filling them, so debug output can be misleading.
- Legacy detection assumes a responding non-`0xff` status byte is DataFlash.
- OTP write support differs by chip revision and is deliberately absent for revision C parts.
- Geometry and page-size mode must match the chip's current binary/non-binary page configuration.

## Test/Build Signals
- Build coverage depends on `CONFIG_MTD_DATAFLASH`, with optional OTP and write-verify branches.
- Probe logs the detected chip name, size, page size, and OTP tag.
- Functional signals are successful SPI JEDEC/status reads, MTD registration, page-aligned erase acceptance, and partition visibility.
