# Research: sources/linux/drivers/net/ethernet/qualcomm/qca_7k.c

## Purpose
This file implements low-level QCA7000/QCA7K SPI register access helpers. It sends internal register read/write commands over SPI, supports legacy split-command transfers, tracks SPI errors, and optionally verifies register writes by reading back the value.

## Important APIs/Data Structures
- `qcaspi_spi_error()` records a SPI fault, logs it, and marks the device sync state unknown if it had been ready.
- `qcaspi_read_register()` reads a 16-bit internal register.
- `qcaspi_write_register()` writes a 16-bit internal register and retries readback verification when requested.
- `__qcaspi_write_register()` is the internal raw write helper.
- The helpers operate on `struct qcaspi` from `qca_spi.h`.

## Control Flow
Read builds a two-transfer SPI message: command word followed by a 16-bit receive word. In legacy mode it performs command and data phases as separate `spi_sync()` calls. Write mirrors that with command and value transmit transfers. The public write helper loops until the written value is confirmed or the retry limit is exceeded.

## Dependencies
The file depends on Linux SPI and netdevice logging APIs, `qca_7k.h` for command/register bits, and `qca_spi.h` through that header for device state and stats.

## Integration Points
`qca_spi.c` uses these helpers for sync/reset, interrupt acknowledge/enable, buffer sizing, TX/RX availability, and optional probe signature checks. `qca_debug.c` uses `qcaspi_read_register()` to expose ethtool register dumps.

## Risks
SPI transfer failures demote sync only if the device was ready, so callers still need to handle errors in other states. Register write verification can add latency and depends on reliable readback. Legacy mode changes message boundaries, so controller behavior differs between modes. The function returns mismatch as a boolean-style nonzero value after retries rather than a standard errno.

## Test/Build Signals
Build with the QCA SPI driver. Runtime signals include successful signature reads, no `"spi error"` logs during normal traffic, increasing `write_verify_failed` only on bad links, and stable sync in `QCASPI_SYNC_READY`.
