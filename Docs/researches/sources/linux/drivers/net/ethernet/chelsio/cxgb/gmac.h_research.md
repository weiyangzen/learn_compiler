# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb/gmac.h

## Purpose

`gmac.h` defines the generic MAC abstraction used by the cxgb driver. It separates board-specific MAC implementations, such as PM3393 and VSC7326, from common netdev code by describing MAC statistics, operations, instance state, and global MAC-family hooks.

## Important APIs/Data Structures

- `MAC_STATS_UPDATE_FAST` and `MAC_STATS_UPDATE_FULL` tell a MAC statistics implementation how aggressive a counter update should be.
- `MAC_DIRECTION_RX` and `MAC_DIRECTION_TX` are bitmasks used to enable or disable receive and transmit paths independently.
- `struct cmac_statistics` is the shared statistics payload. It includes transmit and receive octet, unicast, multicast, broadcast, pause, error, collision, length, runt, jabber, symbol, jumbo-frame, and jumbo-octet counters.
- `struct cmac_ops` is the main operation table. It covers destruction, reset, interrupt control, interrupt handling, RX/TX enable and disable, loopback, MTU, receive mode, speed/duplex/flow-control, statistics update, and MAC address get/set.
- `struct cmac` contains the common per-MAC state: statistics, adapter pointer, operation table, and implementation-private `cmac_instance`.
- `struct gmac` describes a MAC family with a statistics update period, a `create()` factory, and a board-level `reset()` hook.
- `t1_pm3393_ops` and `t1_vsc7326_ops` are exported MAC families.

## Control Flow

Common code obtains a `struct cmac` through a `struct gmac` factory, then drives all MAC behavior through `cmac->ops`. For example, the netdev open path resets the MAC, sets the station address, applies receive mode, starts PHY link negotiation, and enables RX/TX. The close path disables RX/TX. Etthool and netdev statistics call the MAC statistics update operation.

## Dependencies

The header includes `common.h` for adapter and receive-mode types. It assumes Linux networking types such as `u8` and `ETH_ALEN` are available through the included driver headers. Concrete implementations in this work item include `pm3393.c`; another implementation is declared but not included in the listed file set.

## Integration Points

- `cxgb2.c` calls `cmac_ops` from netdev open/close, MTU, MAC address, RX mode, pause, link settings, statistics, and ethtool paths.
- `pm3393.c` implements this abstraction for the PM3393 10G MAC/PHY device.
- PHY link code feeds negotiated speed, duplex, and pause settings back into MAC operations.
- `sge.c` and ethtool reporting consume `cmac_statistics` indirectly through `cxgb2.c`.

## Risks

The abstraction depends on each implementation honoring the same semantics for enable/disable, statistics update, and flow control. Optional function pointers must be checked by callers before use; `cxgb2.c` does this for MTU and MAC address operations. Counter names are shared across MACs, but hardware support and rollover behavior can differ.

## Test/Build Signals

Compile-time signals include successful operation-table initialization by MAC implementations and callers matching function signatures. Runtime signals include successful interface open/close, correct receive-mode changes, ethtool statistics consistency, MTU and MAC-address updates taking effect, and link-state changes applying speed/duplex/flow-control to the MAC.
