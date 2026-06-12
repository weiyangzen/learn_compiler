# Research: sources/linux/drivers/net/can/spi/mcp251xfd/mcp251xfd-crc16.c

## Purpose
`mcp251xfd-crc16.c` implements the MCP251xFD-specific CRC16 calculation used by the driver when the controller quirks request CRC-protected SPI register or RAM accesses. It exists because the generic Linux CRC16 helper does not match this controller's bit-shift behavior.

## Important APIs/data structures
The file contains a static 256-entry `mcp251xfd_crc16_table`, the byte-step helper `mcp251xfd_crc16_byte()`, the buffer helper `mcp251xfd_crc16()`, and two exported driver-local APIs declared in `mcp251xfd.h`: `mcp251xfd_crc16_compute()` and `mcp251xfd_crc16_compute2()`.

## Control flow
CRC calculation starts from seed `0xffff`. `mcp251xfd_crc16_compute()` runs one contiguous byte buffer through the table-driven loop. `mcp251xfd_crc16_compute2()` computes the CRC over a command buffer first, then continues over a second data buffer without resetting the intermediate CRC. That shape matches SPI read checking where the command and returned payload participate in the same checksum.

## Dependencies
The implementation depends only on basic kernel types and declarations from `mcp251xfd.h`. It has no hardware I/O of its own.

## Integration points
`mcp251xfd-regmap.c`, `mcp251xfd-ring.c`, and `mcp251xfd-tx.c` use these helpers to generate CRC fields for write commands and verify CRC fields for reads. The API is intentionally small and driver-local.

## Risks
A wrong table, seed, byte order, or command/data concatenation rule would break CRC-protected SPI access and surface as `-EBADMSG`, failed probe, failed register reads, or dropped TX/RX activity. Because this helper is used in low-level transfer paths, regressions can look like hardware instability.

## Test/build signals
Compile coverage comes from building the MCP251xFD driver. Runtime signals include successful CRC-enabled probing, no repeated "CRC read error" logs, stable reads from registers such as `OSC` and `TBC`, and successful TX RAM writes when `MCP251XFD_QUIRK_CRC_TX` is active.
