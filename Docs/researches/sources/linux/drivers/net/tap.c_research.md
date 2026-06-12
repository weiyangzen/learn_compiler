# Research: sources/linux/drivers/net/tap.c

## Purpose
`tap.c` is the common TAP character-device library used by virtual Ethernet-style drivers. It connects userspace file descriptors to netdevices through per-file queues, routes received skbs into userspace rings, turns userspace writes or socket sends into skbs transmitted on the backing netdevice, and provides tun/tap-compatible ioctls, socket accessors, and cdev/minor management.

## Important APIs/data structures
Exported APIs include `tap_del_queues()`, `tap_handle_frame()`, `tap_get_minor()`, `tap_free_minor()`, `tap_get_socket()`, `tap_get_ptr_ring()`, `tap_queue_resize()`, `tap_create_cdev()`, and `tap_destroy_cdev()`.

The file operates on `struct tap_dev` and `struct tap_queue` supplied by the including TAP users. Locally important structures include `struct major_info`, the `tap_proto` socket protocol, `tap_fops`, and `tap_socket_ops`. Queue state uses `ptr_ring`, `struct socket`, `struct sock`, RCU pointers between queues and devices, and queue counters such as `numvtaps` and `numqueues`.

## Control flow
Device setup uses `tap_create_cdev()` to allocate a character-device major and register a `cdev`. `tap_get_minor()` allocates a per-device minor from an IDR and records the backing `tap_dev`. Opening the cdev with `tap_open()` creates a `tap_queue`, initializes its socket, wait queue, ptr ring, and file private data, and later ioctls attach it to a `tap_dev`.

Ingress from the backing netdevice enters `tap_handle_frame()`, which selects a queue with `tap_get_queue()`, clones or orphan-checks skb state as needed, enqueues the skb into the selected `ptr_ring`, and wakes readers. Userspace reads through `tap_read_iter()` or `tap_recvmsg()`, which call `tap_do_read()` and `tap_put_user()` to copy skb bytes, optional virtio net headers, and VLAN tags to the caller.

Egress from userspace enters `tap_write_iter()` or `tap_sendmsg()`, which call `tap_get_user()` or `tap_get_user_xdp()`. These parse optional virtio net headers, allocate or build skbs, support zerocopy where possible, set Ethernet protocol and VLAN header offsets, then submit the skb with `dev_queue_xmit()`.

Queue attach/detach uses `tap_set_queue()`, `tap_enable_queue()`, `tap_disable_queue()`, and `tap_put_queue()` under RTNL plus RCU synchronization. Release detaches the queue, drops socket references, and frees pending ring packets.

## Dependencies
The file depends on Ethernet helpers, if_tap/if_tun UAPI flags, VLAN helpers, virtio net header conversion from `tun_vnet.h`, skbuff and GSO APIs, `ptr_ring`, XDP buffer conversion, sock and socket infrastructure, cdev/IDR filesystem plumbing, net namespaces, RTNL locking, RCU, wait queues, and user-copy/iov_iter helpers.

Offload control depends on netdev features such as `NETIF_F_GSO`, `NETIF_F_SG`, `NETIF_F_FRAGLIST`, `NETIF_F_GRO`, `NETIF_F_LRO`, TSO, checksum, and UDP segmentation flags.

## Integration points
Drivers such as macvtap use this file as a reusable TAP backend. They provide `struct tap_dev`, install `tap_handle_frame()` as an RX handler, create/destroy cdevs, allocate minors, and optionally provide callbacks such as `update_features` and `count_tx_dropped`.

Userspace integrates through `/dev` character devices, tun/tap ioctls (`TUNSETIFF`, `TUNGETIFF`, `TUNSETQUEUE`, `TUNGETFEATURES`, `TUNSETSNDBUF`, `TUNSETOFFLOAD`, MAC address ioctls), read/write, poll, and packet-socket-like sendmsg/recvmsg via `tap_get_socket()`.

## Risks
Lifetime management is the main risk. Queue objects are referenced by files, sockets, rings, RCU readers, and the backing netdevice; attach/detach must maintain `tap->taps[]`, `queue_index`, socket references, and `numqueues` consistently.

Userspace packet parsing is security-sensitive. Virtio net header sizes, GSO flags, VLAN depth, iov lengths, zerocopy fragment counts, and XDP buffer layout must be validated before building skbs. Bad accounting can leak buffers, corrupt packet metadata, or submit malformed skbs.

Feature negotiation is subtle because tun/tap offload semantics invert some receive-offload expectations. Incorrect `set_offload()` behavior can expose userspace to packets it cannot parse or disable needed GSO/GRO support.

## Test/build signals
Build validation should catch exported symbol signatures, file operation callbacks, socket ops, cdev setup, and feature flag availability. Runtime tests should cover cdev create/destroy, minor allocation/free, queue attach/detach, multiqueue selection, read/write and sendmsg/recvmsg paths, poll wakeups, offload ioctl combinations, virtio net header sizes, VLAN-tagged packets, zerocopy send, XDP pointer send, ring resize, device removal while files remain open, and nonblocking/error paths.
