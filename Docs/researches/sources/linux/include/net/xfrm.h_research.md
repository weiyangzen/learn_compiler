# Research: sources/linux/include/net/xfrm.h

## Purpose
This header is the central in-kernel XFRM/IPsec contract. It defines security association state, policy database entries, templates, protocol/mode/type callbacks, offload metadata, key-manager hooks, skb control blocks, algorithm helpers, tunnel/protocol registration, policy/state management APIs, replay handling, netlink helpers, BPF hooks, and NAT keepalive entry points.

## Important APIs/Data Structures
- `struct xfrm_state` models an SA with IDs, selectors, marks, lifetimes, algorithms, replay windows, encapsulation, NAT keepalive, offload state, modes, type callbacks, security context, and private data.
- `struct xfrm_policy` models SPD entries with selector, priority, action, templates, lifetime, queue, security context, and optional device offload.
- `struct xfrm_tmpl`, `struct xfrm_type`, `struct xfrm_type_offload`, `struct xfrm_mode_cbs`, `struct xfrm_mgr`, and AF info structs define resolution, transform protocol, mode, offload, and key-manager pluggability.
- Inline helpers cover references, address matching, flow ports, algorithm length/cloning, replay clone, offload checks, mark/if_id netlink attributes, and tunnel checks.

## Control Flow
Outbound flow lookup matches policies, resolves templates into states, builds dst bundles, applies mode/type output, and optionally offloads crypto/packet processing to devices. Inbound paths parse SPI/sequence, find states, check replay, decrypt/authenticate/decapsulate through type and mode callbacks, and deliver or report errors. Key managers receive acquire/expire/migrate/mapping notifications. Policy and state walkers, hash rebuilds, allocation, deletion, and flush APIs manage SAD/SPD lifecycle.

## Dependencies
The header depends on Linux XFRM/PF_KEY/IPsec UAPI, sockets, dst/route/IPv6 flow APIs, netdevice offload, audit, security network XFRM, netlink attributes, GRO cells, BPF conditionals, per-net sysctls/statistics, timers, hrtimers, RCU, refcounts, and crypto algorithm descriptors.

## Integration Points
It connects IPv4/IPv6 input/output, IPsec protocols ESP/AH/IPCOMP/IPTFS, xfrm interfaces, policy routing, key managers (`pfkey`, xfrm_user), audit/LSM, hardware offload drivers, UDP encapsulation, tunnels, BPF xfrm hooks, and NAT keepalive.

## Risks
This surface is security-critical. Selector matching, replay windows, lifetimes, offload device tracking, policy priority, and netlink attribute validation must be exact. Reference counting spans states, policies, modules, dsts, and netdevices. Optional offload and BPF paths can diverge from software behavior. Address prefix helpers must avoid undefined shifts, and algorithm clone sizes depend on user-provided lengths.

## Test/Build Signals
Build should cover IPv4/IPv6, audit/security, hardware offload enabled/disabled, xfrm_user, BPF, and NAT keepalive combinations. Runtime tests should cover policy lookup/action, SA add/delete/expire, replay/ESN, tunnel and transport modes, UDP encapsulation, migration, offload fallback, netlink dump/attribute validation, audit events, and cross-namespace cleanup.
