# Research: sources/linux/drivers/net/ethernet/sfc/falcon/filter.h

## Purpose
This header defines the generic EF4 hardware filter specification used by Falcon-architecture filtering code. It describes what packet fields may be matched, filter priority and behavior flags, and helper initializers/setters for common RX, TX, IPv4, Ethernet, and default unicast/multicast filters.

## Important APIs/Data Structures
`enum ef4_filter_match_flags` names supported match fields: local/remote hosts, MACs, ports, EtherType, VLAN IDs, IP protocol, and local MAC I/G bit. `enum ef4_filter_priority` controls replacement policy from hint to required. `enum ef4_filter_flags` distinguishes RX, TX, RSS, scatter, and automatic-filter override behavior.

`struct ef4_filter_spec` is the central 64-byte specification. It contains packed metadata (`match_flags`, `priority`, `flags`, `dmaq_id`, `rss_context`) and match values (`outer_vid`, `inner_vid`, MAC addresses, EtherType, protocol, IPv4/IPv6 host arrays, and ports). Helpers include `ef4_filter_init_rx()`, `ef4_filter_init_tx()`, `ef4_filter_set_ipv4_local()`, `ef4_filter_set_ipv4_full()`, `ef4_filter_set_eth_local()`, `ef4_filter_set_uc_def()`, and `ef4_filter_set_mc_def()`.

## Control Flow
Callers must first initialize a `struct ef4_filter_spec` as RX or TX. Setter helpers then OR the required `match_flags` and fill the associated fields. IPv4 helpers set `ETH_P_IP`, transport protocol, host, and port fields. Ethernet helpers validate that at least a VLAN or MAC is provided, then set outer VID and local MAC. Default unicast/multicast helpers set the local MAC I/G match and, for multicast, set the low bit in `loc_mac[0]`.

## Dependencies
The header depends on Linux integer and Ethernet definitions, byte-order conversion through `htons()`, and `ether_addr_copy()`. It is a contract for NIC-specific filter implementations exposed through `struct ef4_nic_type` filter callbacks.

## Integration Points
Filter specifications are inserted, removed, queried, and counted through Falcon filter operations declared in `nic.h` and callback slots in `net_driver.h`. RX queue selection uses `dmaq_id`, with `EF4_FILTER_RX_DMAQ_ID_DROP` representing drop filters. RSS-capable filters use `EF4_FILTER_FLAG_RX_RSS` and `rss_context`. Scatter mode coordination is represented by `EF4_FILTER_FLAG_RX_SCATTER`.

## Risks
The structure relies on callers using the initializer helpers; uninitialized bits can create invalid match combinations. Hardware supports only some match combinations, so this generic representation can describe filters that a specific NIC cannot install. The bitfield packing assumes `dmaq_id` fits 12 bits and that match values remain aligned for hashing. Byte-order mistakes on ports, VLANs, EtherType, or IP addresses would cause filters to miss traffic.

## Test/Build Signals
Build coverage comes from filter users compiling against the inline helpers and enum names. Functional signals include successful RX/TX filter insertion, correct queue delivery, RSS distribution, multicast/unicast default behavior, and expected `-EINVAL` from `ef4_filter_set_eth_local()` when neither VID nor MAC is supplied. RFS and ethtool filter tests can expose priority and replacement bugs.
