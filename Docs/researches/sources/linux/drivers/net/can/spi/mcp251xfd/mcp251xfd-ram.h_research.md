# Research: sources/linux/drivers/net/can/spi/mcp251xfd/mcp251xfd-ram.h

## Purpose
`mcp251xfd-ram.h` declares the RAM layout model used to divide a fixed controller RAM region between RX objects, TX objects, and coalescing FIFO reservations.

## Important APIs/data structures
The header defines `CAN_RAM_NUM_MAX`, `enum can_ram_mode`, `struct can_ram_obj_config`, `struct can_ram_config`, `struct can_ram_layout`, and `can_ram_get_layout()`. Object config records per-mode object sizes and defaults, minimum/maximum counts, FIFO count, and minimum FIFO depths. Layout records default, maximum, current, and coalescing object counts.

## Control flow
There is no executable flow in this header. It establishes the data contract consumed by `mcp251xfd-ram.c`, `mcp251xfd-ethtool.c`, and `mcp251xfd-ring.c`.

## Dependencies
The header includes `<linux/ethtool.h>` for `struct ethtool_ringparam` and `struct ethtool_coalesce`, which appear in the helper prototype.

## Integration points
`mcp251xfd_ring.c` provides the MCP251xFD-specific `mcp251xfd_ram_config` instance using hardware object sizes and RAM limits. Ethtool code and ring allocation both call the declared helper to keep user-visible configuration and runtime allocation synchronized.

## Risks
Because counts are stored in `u8`, new hardware with larger FIFO counts or RAM would need widened fields. The `CAN_RAM_NUM_MAX` sentinel is `-1`, so assignments into unsigned fields rely on intended conversion behavior.

## Test/build signals
Build signals are successful compilation of RAM, ring, and ethtool modules. Runtime signals are coherent ethtool ring maxima and valid ring allocation in both CAN-classic and CAN-FD modes.
