# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb/cphy.h

## Purpose
This header defines the PHY abstraction layer for the Chelsio T1 `cxgb` driver. It provides MDIO operations, PHY event/status constants, the PHY operation vtable, the concrete PHY instance state, MDIO wrapper helpers, an initializer, and factory operations for supported PHY implementations.

## Important APIs/Data Structures
- `struct mdio_ops` supplies board-specific MDIO initialization, read/write callbacks, and mode support flags.
- PHY interrupt cause constants include link change, generic error, and FIFO error.
- PHY status bits include link up, autoneg ready, and autoneg enabled.
- `struct cphy_ops` is the PHY method table for destroy, reset, interrupt control, autoneg control, advertisement, loopback, speed/duplex forcing, and link-status reads.
- `struct cphy` stores PHY state machine data, associated adapter, delayed work, status counters, ELMER GPIO state, operation table, MDIO interface, and instance pointer.
- Inline wrappers `cphy_mdio_read`, `cphy_mdio_write`, `simple_mdio_read`, and `simple_mdio_write` adapt the kernel MDIO interface to Chelsio PHY code.
- `cphy_init` fills a `struct cphy` from a netdevice, PHY address, PHY operations, and board MDIO operations.
- `struct gphy` is a factory/reset interface for PHY implementations.

## Control Flow
There is no standalone runtime loop here. PHY implementation files allocate a `struct cphy`, call `cphy_init`, and expose a `struct gphy` factory. Driver code uses `cphy->ops` to reset PHYs, enable interrupts, restart autonegotiation, advertise capabilities, set loopback or speed/duplex, and query link state. MDIO helper calls flow through `cphy->mdio.mdio_read` and `mdio_write` with the configured port address and MMD.

## Dependencies
- `common.h` for `adapter_t`, `struct board_info`, and shared driver context.
- Linux `mdio_if_info` through headers included by `common.h`.
- PHY implementation objects such as MY3126, MV88E1xxx, VSC8244, and MV88X201X provide the extern `struct gphy` symbols.

## Integration Points
- `struct board_info` in `common.h` points to `struct gphy` and `struct mdio_ops` instances declared or shaped here.
- MAC/link code calls `cphy_ops` methods during link start and link-change processing.
- The T1 build includes different PHY implementation objects based on `CHELSIO_T1_1G` and the fixed 10G object list.

## Risks
- `cphy_mdio_read` stores `-1` in `*valp` on errors, so callers must use the return code rather than only the output value.
- The initializer only fills MDIO callbacks when `mdio_ops` is non-null; code using `cphy->mdio` must ensure callbacks are present.
- Operation tables are function-pointer contracts; missing methods or wrong MMD capability bits can break link management for a board.
- Delayed PHY work and interrupt handling depend on implementation files not shown here, so lifetime rules must keep `struct cphy` valid until work is canceled.

## Test/Build Signals
- Build the T1 driver with all PHY implementations selected by the Makefile to verify extern factories and operation table signatures.
- Runtime validation should cover MDIO reads/writes, PHY reset, autonegotiation, interrupt handling, link-status reporting, loopback, and forced speed/duplex on supported boards.
