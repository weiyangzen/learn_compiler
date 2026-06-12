# Research: sources/linux/net/batman-adv/distributed-arp-table.c

## Purpose
Implements DAT, the distributed ARP table. It caches IPv4-to-MAC mappings per VLAN, propagates mappings through a DHT-like candidate selection over originators, answers or suppresses ARP traffic when cache data is available, snoops DHCPACKs, advertises DAT capability through TVLVs, purges stale cache entries, and dumps cache state via netlink.

## Important APIs/data structures
Exports `batadv_dat_init()`, `batadv_dat_free()`, `batadv_dat_status_update()`, ARP request/reply snooping functions, DHCPACK snooping functions, `batadv_dat_drop_broadcast_packet()`, and `batadv_dat_cache_dump()`. Key structures include `struct batadv_dat_entry`, `struct batadv_dat_candidate`, `bat_priv->dat.hash`, `bat_priv->dat.work`, `batadv_dhcp_packet`, and DAT address values derived from originator hashes.

## Control flow
Initialization creates a 1024-bucket hash, starts periodic purge work, registers the DAT TVLV handler, and publishes local capability when enabled. Outgoing ARP requests update the sender mapping, answer locally if the target is cached and acceptable under BLA, or send a DHT GET to selected candidates. Incoming ARP requests can be answered from cache and consumed. ARP replies update local cache and outgoing replies propagate PUTs for both endpoints. DHCPACK paths parse IP/UDP/DHCP fields and store server/client mappings. Candidate selection scans the originator hash for DAT-capable nodes closest in the DHT ring, then sends cloned payloads as unicast 4-address DAT subtypes. Purge work removes timed-out entries.

## Dependencies
Uses BLA claim checks, hard-interface primary selection, shared hash helpers, netlink, originator/router lookup, send helpers, TT lookup, TVLV registration, ARP/VLAN/IP/UDP parsing, workqueues, RCU, spinlocks, and krefs.

## Integration points
Called by mesh receive/transmit paths around ARP and DHCP traffic. Originator capability is updated from OGM TVLV processing. Hard-interface primary address updates recalculate the local DAT address through header inlines. Netlink diagnostics call the cache dump path.

## Risks
Packet parsing is safety-critical because functions may pull or inspect skb data at several encapsulation offsets. Cache lookup compares IP and stores VID but the compare helper only memcmp's the leading IP-sized field, so hash/candidate behavior must be reviewed with structure layout expectations. Incorrect BLA integration can generate duplicate ARP replies on bridged backbones. Candidate selection scans the full originator hash and depends on refcount handling for each selected candidate.

## Test/build signals
Build requires `CONFIG_BATMAN_ADV_DAT`, ARP/DHCP protocol structures, and all batman-adv helpers. Runtime signals include DAT debug logs, DAT GET/PUT and cached-reply counters, TVLV capability changes, and netlink cache dumps. Tests should cover VLAN ARP parsing, outgoing/incoming request handling, duplicate reply dropping, DHCPACK parsing including malformed options, cache aging, DHT candidate selection, and broadcast fallback suppression.
