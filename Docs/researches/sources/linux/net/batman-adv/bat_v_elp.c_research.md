# Research: sources/linux/net/batman-adv/bat_v_elp.c

## Purpose
`bat_v_elp.c` implements BATMAN V Echo Location Protocol neighbor discovery and single-hop throughput estimation. It sends periodic ELP broadcasts, optional WiFi unicast probes, updates hard-interface neighbor metrics, and processes received ELP packets.

## Important APIs/Data Structures
Important state lives in `struct batadv_hard_iface_bat_v`, including `elp_skb`, `elp_wq`, `elp_seqno`, `elp_interval`, flags, and throughput override. Neighbor metric updates use `struct batadv_hardif_neigh_node` and EWMA throughput. Public APIs are `batadv_v_elp_iface_enable`, `batadv_v_elp_iface_disable`, `batadv_v_elp_iface_activate`, `batadv_v_elp_primary_iface_set`, and `batadv_v_elp_packet_recv`.

## Control Flow
Interface enable allocates a template ELP skb, initializes packet type/version, randomizes seqno, sets duplex/default-warning flags, initializes delayed work, and starts a jittered timer. Periodic work skips deactivating/inactive interfaces, sends a broadcast ELP with seqno and interval, probes WiFi neighbors when recent unicast traffic is insufficient, queues neighbor metric updates outside RCU, then reschedules. Throughput is read from overrides, cfg80211 station info, tx bitrate estimates, ethtool link settings, or a default value. Receive path validates management packets, rejects self-originated packets and non-BATMAN_V meshes, then updates originator and hard-interface neighbor timestamps and ELP sequence data.

## Dependencies
The file depends on cfg80211, ethtool, rtnl locking, skbuff/workqueue APIs, BATMAN-adv hard-interface/originator/routing/send helpers, OGMv2 originator lookup, logging, and packet UAPI definitions.

## Integration Points
`bat_v.c` calls ELP enable/disable/activate/primary-set hooks and registers `batadv_v_elp_packet_recv` for `BATADV_ELP`. `bat_v_ogm.c` provides originator lookup used when ELP neighbors appear. Routing uses updated neighbor/throughput state for BATMAN V decisions.

## Risks
The throughput path must avoid deadlocks by using `rtnl_trylock`, because delayed work can be canceled while rtnl is held. cfg80211 station info content must be released. RCU list traversal cannot sleep, so metric updates are deferred through a temporary queue. Missing driver throughput information causes default metrics and user warnings, which may affect route quality.

## Test/Build Signals
Build with BATMAN V and cfg80211 combinations allowed by Kconfig. Runtime signals include periodic ELP broadcast, received ELP neighbor creation, seqno-old packet filtering, throughput override behavior, cfg80211/ethtool/default metric paths, WiFi probe transmission, and clean disable canceling work and freeing `elp_skb`.
