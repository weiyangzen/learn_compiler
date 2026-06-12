# Research: sources/linux/include/linux/netdev_features.h

## Purpose
This header defines the bitset type and feature masks used to advertise, combine, and constrain network device offload capabilities. It covers checksum, scatter-gather, VLAN, segmentation, GRO/LRO, TLS, XFRM, MACsec, HSR, and virtual-device feature groups.

## Important APIs/Data Structures
- `typedef u64 netdev_features_t` is the feature bitset storage type.
- The main enum assigns bit numbers for every `NETIF_F_*` feature and reserves `NETDEV_FEATURE_COUNT`.
- `__NETIF_F_BIT()` and `__NETIF_F()` build feature masks from bit indexes.
- Individual masks such as `NETIF_F_HW_CSUM`, `NETIF_F_GSO_UDP_L4`, `NETIF_F_HW_TLS_TX`, and `NETIF_F_HW_HSR_DUP` expose named features.
- Iteration helpers `find_next_netdev_feature()` and `for_each_netdev_feature()` walk set feature bits from high to low.
- Group masks include `NETIF_F_ETHTOOL_BITS`, `NETIF_F_GSO_MASK`, `NETIF_F_CSUM_MASK`, `NETIF_F_ALL_TSO`, `NETIF_F_GSO_SOFTWARE`, `NETIF_F_ONE_FOR_ALL`, `NETIF_F_ALL_FOR_ALL`, VLAN feature masks, and upper-device feature masks.
- `netdev_base_features()` derives base features for feature aggregation.

## Control Flow
Drivers and networking core code manipulate `netdev_features_t` bitmasks. Feature aggregation and validation use group masks to decide which features can be changed, inherited, disabled by upper devices, or shared across stacked devices. The iterator scans enabled feature bits using `fls64()`.

## Dependencies
The header depends on `linux/types.h`, `linux/bitops.h`, and architecture byteorder definitions.

## Integration Points
It integrates network drivers, netdevice core, ethtool feature toggling, virtual/stacked devices, checksum/GSO/GRO code, VLAN acceleration, TLS/IPsec/MACsec offloads, and documentation/string tables that must track enum additions.

## Risks
New feature bits must be added before `NETDEV_FEATURE_COUNT` and synchronized with `netdev_features_strings[]` and networking documentation. `netdev_features_t` is 64-bit, so feature count growth must remain within the type width. Contradictory checksum bits, especially `NETIF_F_HW_CSUM` with IP/IPV6-specific checksum bits, must be avoided.

## Test/Build Signals
Build signals include drivers and ethtool/common code compiling after enum changes. Runtime tests should cover ethtool feature toggles, stacked-device feature propagation, checksum/GSO/GRO offload behavior, VLAN feature inheritance, and iteration over high-numbered feature bits.
