# Research: sources/linux/drivers/infiniband/ulp/ipoib/ipoib_ethtool.c

## Purpose
`ipoib_ethtool.c` provides the ethtool operations for IPoIB netdevices. It reports driver and firmware information, exposes selected netdev statistics, maps InfiniBand link speed/width to ethtool link settings, and supports receive CQ moderation configuration.

## Important APIs and Data Structures
`ipoib_set_ethtool_ops()` installs a static `ethtool_ops` table. `struct ipoib_stats` maps ethtool stat names to offsets in `struct rtnl_link_stats64`, and `ipoib_gstrings_stats[]` exposes RX/TX packets, bytes, errors, drops, and multicast counters. `ipoib_get_coalesce()` and `ipoib_set_coalesce()` read/write `priv->ethtool` and call `rdma_set_cq_moderation()` on `priv->recv_cq`. `ipoib_get_link_ksettings()` uses `ib_query_port()`, `ib_speed_enum_to_int()`, and `ib_width_enum_to_int()`.

## Control Flow
When ethtool queries the interface, the installed ops call into small read-only helpers. Driver info pulls firmware from `ib_get_device_fw_str()` and bus info from the parent device. Stats copy counters by offset. String and stat-count callbacks expose only the `ETH_SS_STATS` set. Link settings first check carrier; if carrier is down, speed and duplex are unknown, otherwise the IB port is queried and speed is calculated as lane speed times active width. Coalesce setters validate 16-bit limits, attempt RDMA CQ moderation, tolerate `-EOPNOTSUPP`, and cache requested values.

## Dependencies
The file depends on Linux ethtool/netdevice APIs and RDMA core helpers for firmware strings, CQ moderation, and port attributes. It depends on `ipoib_priv()` and `struct ipoib_dev_priv` from `ipoib.h`.

## Integration Points
`ipoib_setup_common()` calls `ipoib_set_ethtool_ops()` during netdev setup. The coalescing path requires `priv->recv_cq` to exist for meaningful hardware moderation, so it integrates with transport initialization in `ipoib_verbs.c`.

## Risks
The stat accessor casts from `dev->stats` to offsets defined for `rtnl_link_stats64`; this mirrors existing driver behavior but is sensitive to structure-width assumptions. Coalescing values are cached even when hardware returns `-EOPNOTSUPP`, which can report requested rather than active moderation on unsupported devices. Link speed is unknown if the IB enum conversion misses a new speed/width value.

## Test and Build Signals
Build signals are straightforward: this file is compiled with IPOIB. Runtime checks include `ethtool -i`, `ethtool -S`, `ethtool -c/-C`, and `ethtool <dev>` while carrier is both down and up. CQ moderation should be checked on hardware that supports and rejects `rdma_set_cq_moderation()`.
