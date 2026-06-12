# Research: sources/linux/drivers/net/can/spi/mcp251xfd/mcp251xfd-ethtool.c

## Purpose
`mcp251xfd-ethtool.c` exposes MCP251xFD ring sizing, IRQ coalescing, and hardware timestamp capability through ethtool. It translates user-visible ring/coalesce settings into a RAM layout that fits the controller's limited 2 KiB message RAM.

## Important APIs/data structures
The file defines `mcp251xfd_ethtool_ops` and the initializer `mcp251xfd_ethtool_init()`. It uses `struct ethtool_ringparam`, `struct ethtool_coalesce`, `struct can_ram_layout`, `mcp251xfd_ram_config`, and fields in `struct mcp251xfd_priv` such as `rx_obj_num`, `tx->obj_num`, `rx_obj_num_coalesce_irq`, and coalescing usec settings.

## Control flow
Getters call `can_ram_get_layout()` to report maximum/current RX and TX pending values and current IRQ coalescing settings. Setters compute a candidate layout and reject changes with `-EBUSY` when they would alter active ring/coalesce state while the netdevice is running. Initialization installs ethtool ops and seeds default CAN-classic RAM layout with coalescing disabled.

## Dependencies
The file depends on Linux ethtool APIs, CAN timestamp ethtool helpers, `mcp251xfd.h`, and the generic MCP251xFD RAM layout helper in `mcp251xfd-ram.c`.

## Integration points
The core registration path calls `mcp251xfd_ethtool_init()` before `register_candev()`. Ring allocation later consumes the values stored here, and RX/TEF handlers use the coalescing values to arm hrtimers and alter FIFO interrupt behavior.

## Risks
Invalid RAM layout calculations can overrun controller RAM or create FIFO sizes that are not powers of two. Runtime changes are deliberately blocked when they would require reallocating active rings; missing that check would risk traffic corruption.

## Test/build signals
Build coverage requires ethtool and CAN timestamp helpers. Runtime checks include `ethtool -g`, `ethtool -G`, `ethtool -c`, `ethtool -C`, expected `-EBUSY` while the interface is up, and successful RX/TX after reopening with modified ring or coalescing settings.
