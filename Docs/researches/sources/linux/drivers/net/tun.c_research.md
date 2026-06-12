# Research: sources/linux/drivers/net/tun.c

## Purpose
`tun.c` implements the Linux universal TUN/TAP driver. It exposes `/dev/net/tun` as a misc character device, creates or attaches TUN/TAP `net_device` instances through ioctls, moves packets between userspace file descriptors and the network stack, and supports multiqueue, persistence, socket-style access, virtio-net headers, TAP Ethernet filtering, NAPI/GRO, zerocopy, and XDP on TAP devices.

## Important APIs/Data Structures
- `struct tun_file` represents one open file/queue: embedded `sock`, `socket`, RCU pointer to `struct tun_struct`, `ptr_ring tx_ring`, NAPI state, queue index, async notification, and XDP RX queue info.
- `struct tun_struct` is the per-netdevice state: queue array, flags, owner/group, feature mask, virtual net header size, TAP filters, classic/eBPF filters, flow table, disabled queues, security blob, XDP program, and ethtool link settings.
- `struct tap_filter`, `struct tun_flow_entry`, and `struct tun_prog` support multicast/unicast TAP filtering, multiqueue flow steering, and RCU-managed socket-filter BPF programs.
- Character-device operations are `tun_chr_open`, `tun_chr_close`, `tun_chr_read_iter`, `tun_chr_write_iter`, `tun_chr_poll`, `tun_chr_ioctl`, compat ioctl, and fasync.
- Netdevice operations are split between TUN (`tun_netdev_ops`) and TAP (`tap_netdev_ops`), with TAP adding Ethernet address validation, RX mode, XDP setup, and XDP transmit.
- Exported helpers `tun_get_socket()`, `tun_get_tx_ring()`, and `tun_ptr_free()` integrate external kernel users with tun file sockets and rings.

## Control Flow
Device creation starts when userspace opens `/dev/net/tun`, producing a detached `tun_file`, then calls `TUNSETIFF`. `tun_set_iff()` either attaches the file to an existing matching device or allocates a new `net_device`, initializes TUN/TAP type-specific fields, registers it, and publishes RCU pointers after queue setup is complete.

Transmit from the kernel network stack to userspace enters `tun_net_xmit()`. It selects a queue, applies TAP multicast filter, socket filter, and optional eBPF filter, trims if requested, orphans the skb, queues it in `tfile->tx_ring`, and wakes poll/read/fasync waiters. Userspace receives this path through `tun_chr_read_iter()` or socket `tun_recvmsg()`, which call `tun_do_read()` and `tun_put_user()` or `tun_put_user_xdp()`.

Receive from userspace into the network stack enters `tun_chr_write_iter()` or socket `tun_sendmsg()`, then `tun_get_user()`. That path parses optional packet-info and virtio-net headers, allocates or builds an skb, applies virtio offload metadata, runs XDP when configured, sets protocol and RX queue metadata, and submits through NAPI/GRO, batched `netif_receive_skb()`, or `netif_rx()`. Socket `sendmsg` can also inject external XDP buffers through `TUN_MSG_PTR` and `tun_xdp_one()`.

Multiqueue steering is maintained by `tun_flow_update()` and `tun_automq_select_queue()`, optionally overridden by `TUNSETSTEERINGEBPF`. Queue detach/attach uses `TUNSETQUEUE`, disabled-queue lists, RCU publishing, `synchronize_net()`, and ptr-ring cleanup.

## Dependencies
This file depends heavily on the network core, rtnetlink, miscdevice, skbuff, XDP/BPF, uio/iov iterators, ptr rings, NAPI, RPS, security hooks, net namespaces, and virtio-net header helpers from `tun_vnet.h`. It uses UAPI ioctls and flags from `linux/if_tun.h`, Ethernet and tunnel header helpers, and optional `CONFIG_COMPAT`, `CONFIG_PROC_FS`, `CONFIG_4KSTACKS`, and RPS behavior.

## Integration Points
- `/dev/net/tun` is registered as misc minor `TUN_MINOR` with nodename `net/tun`.
- Rtnetlink registration exposes link kind `tun` for reporting and deletion, while creation via rtnetlink is explicitly rejected.
- Ioctls are the main userspace control plane: create/attach, persist, owner/group, link type, sndbuf, offloads, carrier, filters, eBPF steering/filtering, vnet header sizing/endian, and namespace queries.
- The file implements `proto_ops` so callers can use the tun file's socket with `sock_sendmsg()` and `sock_recvmsg()`.
- Netdevice notifier hooks resize queue rings on TX queue length changes and wake sockets on device up.
- XDP integrates through `ndo_bpf`, `ndo_xdp_xmit`, generic XDP fallback, redirect flushing, and `SOCK_XDP` marking.

## Risks
Concurrency is subtle: `tun_file` and `tun_struct` are linked by RCU and RTNL, while queue removal, disabled queues, NAPI state, and ptr-ring resizing must stay ordered to avoid use-after-free or partially initialized queue publication. Packet parsing is high risk because userspace controls lengths, iov layout, virtio-net headers, VLAN metadata, and zerocopy mappings. The XDP paths mix page-frag lifetime, skb conversion, redirect/TX ownership, and metadata sizing. Feature negotiation risk is concentrated around `set_offload()`, vnet header size/endian, and tunnel offload assumptions. Filter and eBPF attachment must preserve reference lifetimes and avoid applying TAP-only behavior to TUN.

## Test/Build Signals
Build coverage requires `CONFIG_TUN` and dependencies for net core, misc devices, and optional XDP/BPF paths. Compile signals include exported symbol availability, `MODULE_IMPORT_NS("NETDEV_INTERNAL")`, compat ioctl builds, and proc-fdinfo builds. Runtime signals include `ip tuntap`, `TUNSETIFF` ioctl tests, multiqueue attach/detach, TAP traffic with multicast/promiscuous modes, virtio-net header offload tests, XDP redirect/TX/pass/drop, ethtool coalesce/channel reporting, and namespace/security permission checks.
