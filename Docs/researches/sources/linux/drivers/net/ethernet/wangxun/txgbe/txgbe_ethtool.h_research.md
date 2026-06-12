# Research: sources/linux/drivers/net/ethernet/wangxun/txgbe/txgbe_ethtool.h

## Purpose
`txgbe_ethtool.h` exposes TXGBE ethtool setup and link-settings override functions.

## important APIs/data structures
Declared APIs are `txgbe_get_link_ksettings()` and `txgbe_set_ethtool_ops()`, both operating on `struct net_device` and, for link settings, `struct ethtool_link_ksettings`.

## control flow
The header has no direct logic. Probe installs ethtool operations through `txgbe_set_ethtool_ops()`, and the ethtool core later calls `txgbe_get_link_ksettings()`.

## Dependencies
Consumers require kernel netdevice and ethtool type declarations. Implementation lives in `txgbe_ethtool.c`.

## integration points
`txgbe_main.c` includes this header during probe. The function declarations connect TXGBE-specific ethtool behavior with the shared libwx ethtool framework.

## Risks
Prototype drift would break compilation. Link settings behavior is MAC-type sensitive in the implementation, so callers should not bypass the installed ethtool table.

## test/build signals
Successful TXGBE compilation validates declarations. Runtime validation is visible through ethtool link settings and operation availability.
