# Research: sources/linux/drivers/net/can/spi/mcp251xfd/mcp251xfd-regmap.c

## Purpose
`mcp251xfd-regmap.c` adapts Linux regmap to the MCP251xFD SPI protocol. It provides CRC and non-CRC register/RAM access, supports half-duplex SPI controllers, implements register update-bit semantics, and handles chip errata around IOCON writes and CRC reads.

## Important APIs/data structures
The public API is `mcp251xfd_regmap_init(struct mcp251xfd_priv *priv)`. The file defines `regmap_config` and `regmap_bus` instances for `nocrc` and `crc` buses, shared transfer buffers in `mcp251xfd_priv`, and helpers for gather-write, write, read, update-bits, CRC verification, and map selection. It uses `mcp251xfd_crc16_compute()` and `mcp251xfd_crc16_compute2()`.

## Control flow
Initialization creates or destroys CRC/non-CRC regmaps based on device quirks, then assigns `priv->map_reg` and `priv->map_rx`. Non-CRC access builds SPI commands with big-endian instruction words and little-endian register values. CRC access adds length and checksum bytes and retries read CRC mismatches. Both write paths split IOCON writes that cross the problematic GPIO byte. `reg_update_bits` may skip the read phase for registers where writing masked values is safe or required.

## Dependencies
This file depends on SPI sync APIs, regmap custom bus hooks, unaligned access helpers, MCP251xFD command helpers and quirk flags, CRC16 helpers, and kernel endian conversion.

## Integration points
Core probe calls this before hardware detection and again after model autodetection changes quirks. Core, ring, RX, TEF, TX, dump, and timestamp paths use the resulting regmaps for controller register and RAM I/O.

## Risks
This is a critical failure domain. Incorrect transfer framing, length encoding, endian handling, half-duplex sequencing, update-bit classification, or IOCON split logic can corrupt hardware state. CRC read quirks for `TBC` and first `OSC` reads are deliberate; removing them can break real hardware.

## Test/build signals
Build coverage requires regmap and SPI. Runtime signals include successful probe with CRC and no-CRC variants, no persistent `CRC read error` messages, correct operation on half-duplex SPI controllers, valid GPIO/XSTBYEN behavior after IOCON writes, and stable RX/TX traffic.
