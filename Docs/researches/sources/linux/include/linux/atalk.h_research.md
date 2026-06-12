# Research: sources/linux/include/linux/atalk.h

## Purpose
This header defines kernel-internal AppleTalk networking structures, AARP headers, protocol globals, routing/interface state, and optional proc/sysctl hooks.

## Important APIs and Data Structures
`struct atalk_route` stores device, target, gateway, flags, and next pointer. `struct atalk_iface` stores network device, local address, probe status, netrange, and next pointer. `struct atalk_sock` embeds `struct sock` first and stores source/destination net/node/port fields; `at_sk()` casts from sock to AppleTalk socket. `struct ddpehdr` and `struct elapaarp` model DDP and AARP headers, with `ddp_hdr()` and `aarp_hdr()` accessors. Timing and retry macros define AARP expiry, tick, retransmit, and resolve windows. Externs expose datalink protocols, socket/route/interface lists and locks, default route, AARP sequence ops, sysctl values, protocol init/cleanup, route/device helpers, packet send/probe helpers, and proc/sysctl init/exit stubs.

## Control Flow
AppleTalk sockets and packet paths cast from generic socket/sk_buff objects to AppleTalk-specific headers or socket state. AARP resolution uses timers and retry limits defined here. Optional proc and sysctl registration compiles to no-ops when those subsystems are disabled.

## Dependencies
It includes `net/sock.h` and `uapi/linux/atalk.h`, and uses `struct net_device`, `struct sk_buff`, `struct datalink_proto`, hash/list/rwlock types, `ETH_ALEN`, `HZ`, and seq/proc/sysctl infrastructure from normal kernel networking includes.

## Integration Points
The header integrates AppleTalk DDP sockets, AARP address resolution, netdevice lifecycle, routing, datalink protocol registration, proc diagnostics, and sysctl tuning.

## Risks
The AppleTalk socket layout requires `struct sock` to remain the first member. Packed AARP header access assumes skb transport header is correctly set and sufficiently long. Global lists and locks must be used consistently. Optional `atalk_find_dev()` exists only when `CONFIG_ATALK` is enabled, so callers need config-aware use.

## Test and Build Signals
Build signals include `CONFIG_ATALK`, `CONFIG_SYSCTL`, and `CONFIG_PROC_FS` permutations. Runtime signals include AppleTalk socket creation, route lookup, AARP probing/retransmit behavior, device-down cleanup, proc listing, and sysctl registration.
