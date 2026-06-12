# Research: sources/linux/include/net/amt.h

## Purpose

This header defines the Automatic Multicast Tunneling (AMT) netdevice contract. It contains AMT message formats, gateway/relay state, multicast group and source tracking structures, defaults, and helpers for identifying AMT devices and computing group membership interval timing.

## Important APIs/Data Structures

The enums model AMT message types, set operations, filter decisions, actions, status states, and gateway events. Packed headers describe discovery, advertisement, request, membership query, membership update, and multicast data messages, with endian-specific bitfields matching the protocol wire layout. `struct amt_dev` is the device-level state: netdevices, socket, locks, work items, mode, ports, local/remote/discovery IPs, nonce, keys, readiness flags, query timers, event queue, and relay/gateway limits. Relay state is held in `struct amt_tunnel_list`, with group/source hash tables using `struct amt_group_node` and `struct amt_source_node`.

## Control Flow

AMT devices progress through discovery, advertisement, request, query, and update states using delayed work and queued gateway events. Relay mode maintains a list of tunnels, each with hash buckets of multicast groups and per-group source lists. Gateway mode tracks nonce/MAC state, schedules discovery and request work, and queues receive/send events in `amt_events`. Multicast membership filtering follows the AMT filter/action enums and the RFC 3810 include/exclude source model.

## Dependencies

The header depends on SIPHASH and jhash support, netdevice and RTNL link infrastructure, GRO cells, sockets, RCU, lists, hlist tables, delayed work, and IPv4 plus optional IPv6 address types.

## Integration Points

`netif_is_amt()` identifies rtnetlink devices whose link kind is `"amt"`. AMT code integrates with netdevice lifecycle, RTNL-protected configuration, UDP socket transport on the IANA AMT port, GRO receive path, and multicast membership logic. The `amt_skb_cb` control block attaches tunnel context to packets.

## Risks

Endian-specific bitfields and packed protocol layouts are sensitive to compiler and architecture assumptions. Several structures rely on different locks: global device lock, RTNL for configuration work, per-tunnel locks, and group-node locks. Flexible arrays for hash buckets and source lists require careful allocation sizing. MAC/nonce/key state is security-sensitive because it authenticates gateway/relay exchanges.

## Test/Build Signals

Build signals include AMT netdevice builds with IPv4 and optional IPv6 enabled. Runtime signals include link creation through rtnetlink, discovery/request/query/update transitions, multicast data encapsulation, tunnel garbage collection, group/source timer expiry, and `netif_is_amt()` behavior.
