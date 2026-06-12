# Research: sources/linux/drivers/net/wireless/ti/wl1251/spi.h

## Purpose
`spi.h` defines wl1251 WSPI command and initialization bit fields used by the SPI backend to reset, wake, read, and write the chip.

## Important APIs/Data Structures
Important macros include `WSPI_CMD_READ`, `WSPI_CMD_WRITE`, `WSPI_CMD_FIXED`, `WSPI_CMD_BYTE_LENGTH`, `WSPI_CMD_BYTE_ADDR`, `WSPI_INIT_CMD_*` fields, `WSPI_INIT_CMD_LEN`, and `HW_ACCESS_WSPI_FIXED_BUSY_LEN`.

## Control Flow
The header has no executable logic. Its constants determine how `spi.c` constructs initialization frames and transaction command words, including the byte length shift and CRC-covered init bytes.

## Dependencies
It includes `cmd.h`, `acx.h`, and `reg.h`, although this header primarily supplies SPI protocol constants. It relies on `WL1251_BUSY_WORD_LEN` from shared wl1251 state via included headers.

## Integration Points
Only the SPI backend should use these definitions. `wl1251_spi_wake()` builds the init command from them, and `wl1251_spi_read()`/`wl1251_spi_write()` build 32-bit WSPI transaction headers.

## Risks
Incorrect bit masks or lengths break bus communication before firmware boot. The fixed-busy length derives from the busy word size; changing either side requires validating SPI read framing.

## Test/Build Signals
Compilation of `spi.c` validates macro availability. Runtime validation is successful WSPI wake, valid chip ID read, firmware upload, and stable read/write transfers under traffic.
