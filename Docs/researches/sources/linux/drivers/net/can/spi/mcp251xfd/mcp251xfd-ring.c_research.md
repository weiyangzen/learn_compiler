# Research: sources/linux/drivers/net/can/spi/mcp251xfd/mcp251xfd-ring.c

## Purpose
`mcp251xfd-ring.c` allocates and initializes the software and hardware FIFO/ring layout for MCP251xFD TEF, RX, and TX paths. It also prepares prebuilt SPI messages used for FIFO pointer increments, IRQ re-enablement, and TX request-to-send commands.

## Important APIs/data structures
Public APIs are `mcp251xfd_ring_alloc()`, `mcp251xfd_ring_init()`, `mcp251xfd_ring_free()`, and exported `mcp251xfd_ram_config`. Important structures are `mcp251xfd_tef_ring`, `mcp251xfd_rx_ring`, `mcp251xfd_tx_ring`, `mcp251xfd_tx_obj`, and `can_ram_layout`. The helper `mcp251xfd_cmd_prepare_write_reg()` constructs CRC/no-CRC register write buffers.

## Control flow
Allocation computes CAN or CAN-FD object sizes, recalculates RAM layout on mode switches, allocates RX rings across available RX FIFOs, and sets up RX/TX coalescing hrtimers. Initialization lays out TEF first, then RX FIFOs, then TX FIFO in message RAM, resets software head/tail pointers, builds SPI messages for IRQ enable and UINC operations, records RXIF defaults, logs the RAM layout, and validates RAM use and TEF coalescing constraints.

## Dependencies
The file depends on SPI transfer/message APIs, hrtimers, `can_ram_get_layout()`, CRC helpers, register definitions, and ring helper macros from `mcp251xfd.h`.

## Integration points
`mcp251xfd_open()` calls ring allocation, while `mcp251xfd_chip_start()` calls ring initialization before FIFO programming. RX and TEF handlers consume the prepared `uinc_xfer` arrays. Ethtool settings determine object counts and coalescing values.

## Risks
Incorrect RAM ordering or object size selection would make RX/TX/TEF register addresses overlap. The SPI `cs_change` handling is subtle; a wrong final transfer can leave chip select asserted and corrupt the next command. Coalescing must preserve enough FIFO space and match TEF half-buffer requirements.

## Test/build signals
Runtime logs from `FIFO setup` should show non-overlapping regions and remaining free RAM. Useful tests include CAN-classic and CAN-FD bring-up, ethtool ring/coalesce changes followed by reopen, sustained RX/TX, and no "using more RAM than available" or TEF coalescing errors.
