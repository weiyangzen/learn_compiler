# Research: sources/linux/include/linux/phylib_stubs.h

## Purpose
`phylib_stubs.h` provides an indirection table for selected phylib services so code outside phylib can call PHY timestamping and statistics helpers when phylib is present, while compiling cleanly when it is absent.

## Important APIs/Data Structures
- `struct phylib_stubs` contains function pointers for hardware timestamp get/set, PHY stats, and extended link stats.
- `phylib_stubs` is an exported pointer when `CONFIG_PHYLIB` is enabled.
- Inline wrappers are `phy_hwtstamp_get()`, `phy_hwtstamp_set()`, `phy_ethtool_get_phy_stats()`, and `phy_ethtool_get_link_ext_stats()`.
- Disabled stubs return `-EOPNOTSUPP` for timestamping and no-op for stats.

## Control Flow
Wrappers assert RTNL locking, check whether the global stubs table is registered, and dispatch through it. If phylib is missing or unregistered, timestamping reports unsupported and stats calls do nothing.

## Dependencies
The header includes `linux/rtnetlink.h`, forward-declares ethtool stats, timestamp config, netlink ack, and PHY types, and is gated by `CONFIG_PHYLIB`.

## Integration Points
It links netdevice/ethtool code with phylib without requiring direct hard dependencies in all configurations. It also coordinates registration and unregistration under RTNL.

## Risks
Callers must hold RTNL or trip `ASSERT_RTNL()`. The global function table must remain valid while used; registration discipline under RTNL is the safety mechanism. Unsupported stubs can hide optional stats availability.

## Test/Build Signals
Build signals include phylib-enabled and disabled configurations. Runtime signals include ethtool timestamp operations returning expected values or `-EOPNOTSUPP`, and PHY/link stats being populated only when stubs are registered.
