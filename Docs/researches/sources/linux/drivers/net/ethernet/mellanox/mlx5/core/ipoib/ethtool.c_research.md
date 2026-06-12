# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/ipoib/ethtool.c

## Purpose
`ipoib/ethtool.c` provides ethtool operations for mlx5 enhanced IPoIB netdevices and a limited operation set for PKey child interfaces.

## Important APIs/Data Structures
The file exports `mlx5i_ethtool_ops` and `mlx5i_pkey_ethtool_ops`. Most operations forward to mlx5e ethtool helpers after extracting `struct mlx5e_priv` with `mlx5i_epriv()`.

Local helpers convert InfiniBand PTYS width/rate enums to speed values, calculate link speed in Mbps, mask unsupported RX flow type bits, and wrap RX flow hash/NFC calls.

## Control Flow
Driver info, strings, stats, ring parameters, coalescing, timestamps, flash, RSS hash fields, and RX NFC are delegated to mlx5e helpers. `mlx5i_set_channels()` refuses channel count changes while the parent IPoIB interface has subinterfaces, under RTNL protection. Link settings query IB operational width/protocol and report speed, full duplex if known, `PORT_OTHER`, and autoneg disabled.

RX NFC setup rejects `ETHER_FLOW` because IPoIB is not Ethernet L2. PKey child ethtool operations are limited to driver info, link state, and timestamp info.

## Dependencies
The file depends on `en.h`, `ipoib.h`, and `en/fs_ethtool.h`, plus mlx5 IB port query helpers and generic ethtool definitions.

## Integration Points
`mlx5i_init()` installs `mlx5i_ethtool_ops` on parent IPoIB netdevices. `mlx5i_pkey_init()` installs `mlx5i_pkey_ethtool_ops` on child PKey devices.

## Risks
Forwarded mlx5e helpers assume IPoIB parameters remain compatible with Ethernet-oriented infrastructure. Channel count changes are blocked for parents with active children to avoid queue topology mismatches. Speed mapping returns `SPEED_UNKNOWN` for unsupported PTYS values.

## Test/Build Signals
Runtime test signals include `ethtool -i`, stats, ring/channel/coalesce changes, timestamp queries, link settings, and RX NFC/RSS operations on parent interfaces, plus the intentionally limited command set on PKey child devices.
