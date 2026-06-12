# Research: sources/linux/drivers/net/ethernet/broadcom/asp2/bcmasp_ethtool.c

## Purpose

`bcmasp_ethtool.c` implements the ASP 2.0 driver's ethtool operations. It exposes driver information, message level, link settings via phylib, Wake-on-LAN, wake filter insertion/deletion/query, EEE, standard MAC/RMON/control statistics, private statistics strings, and timestamp info.

## Important APIs/data structures

`struct bcmasp_stats` maps an ethtool stat string to a source type and register offset. `bcmasp_gstrings_stats[]` defines private stats, and its order must match `struct bcmasp_mib_counters` in `bcmasp.h`. Source types include shared RX-control registers, per-interface RX-control registers, and software-maintained MIB counters.

The exported object is `const struct ethtool_ops bcmasp_ethtool_ops`. Wake filter handling uses `struct ethtool_rxnfc`, `struct ethtool_rx_flow_spec`, and `struct bcmasp_net_filter` managed by helpers in `bcmasp.c`.

## Control flow

Stats calls report `ETH_SS_STATS` count and strings, refresh hardware-backed MIB counters only while the netdev is running, then copy 32-bit counters from `intf->mib` into the ethtool data array. Driver info returns `bcmasp` and the parent device name.

WOL get first asks the PHY for its capabilities/options, then overlays MAC wake support if the platform device is wake-capable. WOL set tries PHY WOL first; if that does not fully handle a nonzero WOL request, it validates MAC-supported options, stores per-interface WOL flags/password, and updates shared wake IRQ state under `wol_lock`.

RX classification operations only support wake filters (`ring_cookie == RX_CLS_FLOW_WAKE`) for Ethernet, IPv4 user, TCP/UDP IPv4, and TCP/UDP IPv6 flows. Insertion checks duplicates, allocates a hardware filter location, stores the flow spec, and defers hardware programming until suspend. Deletion releases the filter. Query paths report active rules and locations under `net_lock`.

## Dependencies

The file depends on `bcmasp.h` and `bcmasp_intf_defs.h`, phylib ethtool helpers, ethtool netlink/UAPI structures, unaligned access helpers, netdevice APIs, and platform device naming. It relies on `bcmasp.c` for filter allocation, duplicate detection, active-rule enumeration, release, and WOL IRQ enablement.

## Integration points

`bcmasp_interface_create()` assigns `ndev->ethtool_ops = &bcmasp_ethtool_ops`. The EEE calls proxy to the attached PHY. Standard statistics read UniMAC registers defined in `bcmasp_intf_defs.h`. Wake filters are stored in software during normal runtime and programmed by `bcmasp_netfilt_suspend()` during suspend if `WAKE_FILTER` is enabled.

## Risks

Private stats rely on byte offsets into `struct bcmasp_mib_counters`; adding or reordering either the stats array or struct can corrupt reported values. Wake filter programming is intentionally deferred, so ethtool insertion success does not mean hardware registers are programmed until suspend. Only wake filters are supported; ordinary RX steering/classification returns `-EOPNOTSUPP`. PHY and MAC WOL capabilities are merged, so care is needed when both can provide magic-packet behavior or secure-on password state.

## Test/build signals

Build validation is through the composite `bcm-asp` object. Runtime signals include correct `ethtool -i`, `ethtool -S`, `ethtool --show-eee`, `ethtool --set-eee`, `ethtool -s` link settings through phylib, `ethtool -s wol` behavior, and `ethtool -N/-n` wake-filter insertion, listing, and deletion. Suspend tests should verify stored wake filters actually wake the system.
