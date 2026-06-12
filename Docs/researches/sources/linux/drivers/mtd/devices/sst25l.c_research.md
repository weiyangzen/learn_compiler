# Research: sources/linux/drivers/mtd/devices/sst25l.c

## Purpose
This SPI driver supports SST25LF020A and SST25LF040A NOR flash chips as MTD devices. It implements ID probing, sector erase, byte-stream read, and Auto Address Increment programming.

## Important APIs/Data Structures
- `struct sst25l_flash` holds the SPI device, operation mutex, and embedded `mtd_info`.
- `struct flash_info` and `sst25l_flash_info[]` define supported IDs and geometry.
- Status/control helpers: `sst25l_status()`, `sst25l_write_enable()`, `sst25l_wait_till_ready()`, and `sst25l_erase_sector()`.
- MTD callbacks: `sst25l_erase()`, `sst25l_read()`, and `sst25l_write()`.
- `sst25l_match_device()` issues the legacy read-ID command and matches the two-byte ID.

## Control Flow
Probe reads the chip ID, allocates state, fills MTD NOR geometry from the matched table, and registers optional platform partitions. Erase validates erase-size alignment, waits for readiness, loops over sectors, enables writes, issues sector erase, waits again, and disables writes. Read sends opcode plus 24-bit address followed by a receive transfer. Write requires page-size alignment at the destination, enables writes, sends the first AAI program command with address and byte, then sends subsequent byte pairs after readiness polling, finally disables writes and reports copied bytes.

## Dependencies
- SPI core, MTD core, and optional `flash_platform_data`.
- SST25L command set and status register behavior.
- Jiffies timeout and scheduler rescheduling for busy waits.

## Integration Points
- Binds as an SPI driver named `"sst25l"`.
- Registers `MTD_NORFLASH` with platform-provided name/partitions when available.
- MTD write size and write buffer size are set to the chip page size even though AAI programming proceeds byte by byte.

## Risks
- `sst25l_read()` ignores the return value of `spi_sync()` and can return success after transfer failure.
- `sst25l_write()` overwrites an earlier error with the result of write-disable in the common exit path.
- Only two chip IDs are supported.
- Destination alignment is checked, but length may be partial relative to `writesize`; behavior depends on the AAI loop.

## Test/Build Signals
- Probe logs unknown IDs and detected chip size.
- Erase alignment failures return `-EINVAL`; busy wait timeout returns `-ETIMEDOUT`.
- Successful MTD registration is the main build/runtime integration signal.
