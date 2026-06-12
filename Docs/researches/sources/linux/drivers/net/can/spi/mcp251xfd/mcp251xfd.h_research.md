# Research: sources/linux/drivers/net/can/spi/mcp251xfd/mcp251xfd.h

## Purpose
`mcp251xfd.h` is the shared internal header for the MCP251xFD driver. It defines controller registers, bit fields, SPI instruction encodings, hardware message object layouts, software ring structures, private driver state, quirk flags, inline helpers, and cross-file function prototypes.

## Important APIs/data structures
Major definitions include all MCP251xFD SFR/RAM offsets, CAN object flag masks, oscillator/ECC/CRC/IOCON bits, FIFO sizing constants, quirk flags, `mcp251xfd_hw_*` object structures, SPI command/write buffers, `mcp251xfd_tef_ring`, `mcp251xfd_tx_ring`, `mcp251xfd_rx_ring`, `mcp251xfd_ecc`, `mcp251xfd_regs_status`, `mcp251xfd_devtype_data`, and the central `struct mcp251xfd_priv`. Inline APIs cover model checks, CAN-FD mode detection, SPI command construction, timestamp conversion, object address calculations, ring index arithmetic, and TX/RX/TEF linear lengths.

## Control flow
As a header, it has no standalone runtime flow. Its inline helpers are executed throughout the driver when preparing SPI commands, mapping ring indices to RAM addresses, checking quirk/model state, and assigning timestamps to skbs.

## Dependencies
It includes Linux CAN core/dev/rx-offload, GPIO, kernel, netdevice, regmap, regulator, SPI, timecounter, and workqueue headers. It is included by every MCP251xFD C file in this group.

## Integration points
The header is the module boundary between core, regmap, ring, RX, TEF, TX, timestamp, ethtool, RAM layout, CRC, FIFO setup, and optional dump code. It also exposes the empty `mcp251xfd_dump()` stub when devcoredump support is disabled.

## Risks
Register definitions and structure packing must match hardware and SPI protocol expectations. Ring index helpers assume power-of-two object counts. Changing private state ordering or shared constants can silently affect several compilation units. Endianness annotations on raw SPI buffers are important.

## Test/build signals
The strongest build signal is successful compilation of all MCP251xFD objects. Runtime signals include correct probe, mode transitions, ring setup, CRC-protected transfers, timestamps, RX/TX traffic, and absence of sanity warnings about inconsistent tails or invalid register access.
