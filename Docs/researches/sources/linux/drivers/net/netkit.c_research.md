# Research: sources/linux/drivers/net/netkit.c

## Purpose
This file implements the BPF-programmable `netkit` virtual network device. It creates paired or single devices, forwards packets through optional BPF multi-program chains, supports L2/L3 modes and policies, exposes rtnl attributes, and integrates BPF link/program attach operations plus RX queue leasing for XSK.

## Important APIs/Data Structures
The main object is `struct netkit`, which stores the RCU peer pointer, active BPF multi-program entry, default policy, scrub mode, BPF bundle, mode, pairing type, primary flag, and headroom. `struct netkit_link` wraps a `bpf_link` and target netdev. Exported BPF-facing functions are `netkit_prog_attach`, `netkit_prog_detach`, `netkit_prog_query`, and `netkit_link_attach`. `netkit_link_ops` registers the rtnl link kind.

## Control Flow
TX validates the peer and skb, scrubs forwarding metadata, sets packet type for the peer, runs attached BPF programs until a non-`NETKIT_NEXT` result, then passes, redirects, or drops. Link creation parses primary and peer attributes, enforces mode/pairing constraints, optionally creates the peer netdev, initializes both private structures, registers devices, and RCU-links peers. Open/close update carrier depending on pairing and peer state. Change-link allows only policies to change after creation and only through the primary.

BPF attach/detach/query locates the primary or peer device under RTNL, manipulates `bpf_mprog_entry` state, synchronizes RCU, and commits changes. BPF link operations detach on release, support update, and report ifindex/attach type. Uninit detaches all programs/links and releases RX queue leases. A netdevice notifier removes netkit devices leasing queues from a physical device being unregistered.

## Dependencies
The implementation depends on rtnl link ops, netdevice stats and queue APIs, BPF multi-program infrastructure, BPF links, TCX action value compatibility, RCU, netfilter egress skip helpers, XDP/XSK queue leasing, ethtool, and namespace-aware netdevice creation.

## Integration Points
Userspace creates `netkit` devices through rtnetlink and attaches BPF programs or links through BPF syscalls. The TX path integrates with redirect infrastructure and `__netif_rx`. Single-device mode can expose XSK support through leased physical RX queues. The notifier ties netkit lifetime to leased physical device teardown.

## Risks
Peer pointers and active BPF entries are RCU-protected, so unregister and attach/detach must synchronize before freeing or clearing links. Pair and single modes have different attribute restrictions and XSK behavior. Queue leasing teardown must avoid double-queuing devices during namespace cleanup. Default policy only supports pass/drop, while BPF programs can return redirect/drop/pass/next.

## Test/Build Signals
Tests should create L2/L3 pairs and single devices, validate rejected attribute combinations, pass/drop/redirect through BPF chains, attach/detach/query both fd and link-based programs, change policies, exercise cross-net namespace scrubbing, lease XSK queues in single mode, and unregister leased physical devices. Build asserts must keep NETKIT action values aligned with TCX values.
