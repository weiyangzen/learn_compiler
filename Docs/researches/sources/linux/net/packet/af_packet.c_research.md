# Research: sources/linux/net/packet/af_packet.c

## Purpose

`af_packet.c` implements Linux `PF_PACKET`/`AF_PACKET` sockets. It lets privileged userspace receive and transmit raw link-layer frames, optionally through memory-mapped TPACKET rings, fanout groups, classic/BPF fanout programs, multicast/promiscuous device memberships, virtual net headers, and the legacy `SOCK_PACKET` ABI.

## Important APIs and Data Structures

The central object is `struct packet_sock`, defined in `internal.h` and embedded in `struct sock`. It owns protocol hook state, RX/TX `packet_ring_buffer`s, fanout membership, multicast list, cached device reference, flags, statistics, and mmap accounting. Major socket operations are `packet_create()`, `packet_release()`, `packet_bind()`, `packet_sendmsg()`, `packet_recvmsg()`, `packet_setsockopt()`, `packet_getsockopt()`, `packet_poll()`, and `packet_mmap()`. Packet ingress uses `packet_rcv()`, `tpacket_rcv()`, and legacy `packet_rcv_spkt()`. TX uses `packet_snd()`, `tpacket_snd()`, and `packet_sendmsg_spkt()`. Fanout is represented by `struct packet_fanout` and managed by `fanout_add()`, `fanout_release()`, `packet_rcv_fanout()`, and BPF fanout data helpers.

## Control Flow

Module init registers per-net packet state, a netdevice notifier, the packet proto, and the `PF_PACKET` family. Socket creation checks `CAP_NET_RAW`, allocates `packet_sock`, initializes hooks and ring state, optionally registers a protocol hook, and links the socket into the per-net diagnostic/proc list. Binding rewires the packet hook to a protocol and optional device while detaching/re-attaching safely under `bind_lock` and network RCU synchronization. RX begins from the registered `packet_type` callback, runs BPF filters, prepares address metadata, enforces socket memory or ring room, and queues either skb copies or TPACKET frames to userspace. TX either copies data from `sendmsg()` into an skb or walks mmap TX frames, validates headers/MTU/vnet metadata, then calls `packet_xmit()`.

## Dependencies

This file depends on core socket, skbuff, netdevice, notifier, procfs, BPF filter, virtio-net header, VLAN, timestamping, mmap, RCU, locking, and per-network-namespace infrastructure. It uses `internal.h` for private AF_PACKET structures shared with diagnostics.

## Integration Points

It exposes `PF_PACKET` to userspace, `/proc/net/packet` when procfs is enabled, netdevice membership changes through device multicast/promiscuous APIs, SOCK_DIAG visibility through shared state consumed by `diag.c`, and packet taps through `dev_add_pack()`/`dev_remove_pack()`.

## Risks

The highest risks are memory ordering between kernel/user ring ownership, hook registration races during bind/device teardown, fanout membership lifetime, and mmap teardown while frames are pending. The source snapshot also contains a duplicated `return likely(eth_hdr(...))` line in `packet_extra_vlan_len_allowed()`, which is unreachable after the first return but should still be treated as a suspicious maintenance signal. Ring sizing and TPACKET header offsets are user-controlled and require strict validation to avoid overflows or exposing stale memory.

## Test and Build Signals

Build coverage should include `CONFIG_PACKET`, procfs on/off, BPF enabled, VLAN, virtio-net header, and common 32/64-bit architectures. Runtime signals include creating raw/dgram/legacy packet sockets, binding and rebinding devices, RX/TX with and without mmap rings, fanout modes including BPF, multicast/promiscuous membership cleanup on device unregister, `PACKET_STATISTICS`, `PACKET_AUXDATA`, vnet headers, and clean module init/exit without leaked sockets or notifier warnings.
