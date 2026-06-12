# Research: sources/linux/drivers/net/ethernet/wangxun/ngbe/ngbe_ethtool.h

## Purpose
`ngbe_ethtool.h` exposes the ngbe ethtool setup function to the driver probe code.

## important APIs/data structures
The only declared API is `ngbe_set_ethtool_ops(struct net_device *netdev)`, which installs the driver's `struct ethtool_ops` table on a netdevice.

## control flow
The header has no direct logic. It supports probe-time control flow where `ngbe_main.c` creates the netdevice and then assigns ethtool operations.

## Dependencies
Consumers require `struct net_device` from kernel networking headers. The implementation lives in `ngbe_ethtool.c`.

## integration points
`ngbe_main.c` includes this header and calls the declaration during device initialization.

## Risks
The header is small; risk is limited to prototype drift between probe code and `ngbe_ethtool.c`.

## test/build signals
Successful ngbe compilation validates the declaration. Runtime validation is the presence of ngbe ethtool operations after netdevice registration.
