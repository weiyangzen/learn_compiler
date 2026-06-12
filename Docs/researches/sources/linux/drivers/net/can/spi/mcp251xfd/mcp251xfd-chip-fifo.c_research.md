# Research: sources/linux/drivers/net/can/spi/mcp251xfd/mcp251xfd-chip-fifo.c

## Purpose
This file initializes the MCP251xFD hardware TEF, TX FIFO, RX FIFOs, and RX filter-to-FIFO routing based on ring configuration created elsewhere in the driver.

## Important APIs/data structures
The exported function is `mcp251xfd_chip_fifo_init(const struct mcp251xfd_priv *priv)`. Internal helpers initialize one RX FIFO and one RX filter. It consumes `struct mcp251xfd_priv`, `struct mcp251xfd_tx_ring`, `struct mcp251xfd_rx_ring`, FIFO numbers, object counts, and CAN FD/classic mode state. Register programming uses `MCP251XFD_REG_TEFCON`, `MCP251XFD_REG_FIFOCON()`, and `MCP251XFD_REG_FLTCON()`.

## Control flow
`mcp251xfd_chip_fifo_init()` first programs the TEF size and enables TEF timestamp, overflow, and not-empty interrupts. It then programs the TX FIFO size, transmit enable, transmit-attempt interrupt, payload size, and one-shot versus unlimited retry mode. Finally it iterates all RX rings, programming each RX FIFO size, timestamping, overflow interrupt, not-empty interrupt, payload size, and its hardware filter mapping.

## Dependencies
It depends on Linux bitfield helpers, regmap writes/update-bits, MCP251xFD register definitions and ring iteration macros from `mcp251xfd.h`, and SocketCAN control mode flags.

## Integration points
The core driver calls this during chip setup after rings have been sized and before normal operation. Ring and RX/TEF/TX files later depend on these FIFO sizes, interrupt enables, payload sizes, and filter mappings matching their software ring state.

## Risks
Payload size must match CAN FD mode: 64-byte objects for FD and 8-byte objects for classic CAN. Enabling RX overflow interrupts on all RX FIFOs is intentional for MAB overflow detection; removing it weakens error handling in the core. Any mismatch between `obj_num - 1` hardware encoding and software ring depth can corrupt FIFO indexing.

## Test/build signals
Build validates references through `mcp251xfd.h`. Runtime signals include successful `regmap_write()`/`regmap_update_bits()` during open/setup, RX/TX/TEF interrupts firing as expected, no FIFO overflow during normal traffic, and correct one-shot behavior when `CAN_CTRLMODE_ONE_SHOT` is enabled.
