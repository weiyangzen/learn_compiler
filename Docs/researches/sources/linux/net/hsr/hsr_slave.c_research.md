# Research: sources/linux/net/hsr/hsr_slave.c

## Purpose

`hsr_slave.c` manages HSR/PRP slave and interlink port attachment and receive handling. It validates candidate lower devices, registers the RX handler, links lower devices under the HSR master, adjusts promiscuity/MTU/features, forwards received frames into the HSR forwarding path, and removes ports cleanly.

## Important APIs and Data Structures

- Public APIs are `hsr_invalid_dan_ingress_frame()`, `hsr_port_exists()`, `hsr_add_port()`, and `hsr_del_port()`.
- The RX handler is `hsr_handle_frame()`.
- Internal validation/setup helpers are `hsr_check_dev_ok()` and `hsr_portdev_setup()`.
- It operates on `struct hsr_priv`, `struct hsr_port`, `struct sk_buff`, `struct net_device`, and `struct netdev_lag_upper_info`.

## Control Flow

Incoming frames enter `hsr_handle_frame()` from the registered netdev RX handler. The handler ignores loopback or malformed skb state, resolves the receiving `hsr_port`, drops frames sourced from the local HSR node, rejects invalid DAN ingress frames when tag removal is not offloaded, restores MAC header context, prepares network-header offsets for HSR/PRP-tagged frames, and calls `hsr_forward_skb()`. Interlink receive takes `seqnr_lock` because it assigns sequence numbers shared with other senders.

Port addition validates non-master devices, allocates and links a port under RCU, then for lower ports enables promiscuity unless forwarding is offloaded, creates an upper-device relationship, registers the RX handler, and disables LRO. Port deletion removes the RCU list entry, unregisters the handler, reverses promiscuity/upper linkage, updates master features/MTU, and restores PRP slave-B MAC address when needed.

## Dependencies

The file depends on Ethernet, ARP hardware types, VLAN helpers, rtnetlink extack messages, HSR private state, HSR device helpers, forwarding, and frame registry address checks.

## Integration Points

`hsr_netlink.c` creation flows ultimately call `hsr_add_port()` through device finalization. The forwarding path receives all accepted slave/interlink traffic through `hsr_forward_skb()`. Device teardown and unregister paths call `hsr_del_port()` for each port. The header `hsr_slave.h` exposes RX-handler lookup helpers for other HSR code.

## Risks

RX handling relies on correct skb header state and must carefully consume or pass skb ownership. Device validation prevents unsupported topologies such as HSR-over-VLAN or HSR trees; relaxing it would affect forwarding assumptions. Failure paths in setup must unwind upper links and promiscuity. PRP slave-B address restoration is special-case state that can regress if port type or protocol version checks change.

## Test and Build Signals

Build signals include successful compilation with netdev LAG upper APIs, RX handler APIs, and HSR offload feature flags. Runtime signals include rejected invalid slave devices with extack messages, correct RX handler registration/unregistration, no self-forwarding loops, expected pass/drop behavior for invalid DAN ingress frames, stable MTU/feature recomputation after port changes, and clean teardown without lingering promiscuity.
