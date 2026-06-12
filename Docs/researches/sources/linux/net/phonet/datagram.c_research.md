# Research: sources/linux/net/phonet/datagram.c

## Purpose

`datagram.c` implements the basic ISI datagram transport for Phonet sockets. It backs `SOCK_DGRAM` `AF_PHONET` sockets using protocol number `PN_PROTO_PHONET`.

## Important APIs and Data Structures

The file defines `pn_proto`, a `struct proto` with close, ioctl, init, sendmsg, recvmsg, backlog receive, hash, unhash, and port allocation methods. `pn_dgram_proto` binds this proto to `phonet_dgram_ops` and `SOCK_DGRAM`. Registration functions are `isi_register()` and `isi_unregister()`.

## Control Flow

Socket initialization installs `pn_destruct()` to purge receive queues. `pn_sendmsg()` validates message flags and a `sockaddr_pn` destination, allocates an skb with Phonet headroom, copies the payload, and delegates final header creation and routing to `pn_skb_send()`. `pn_recvmsg()` obtains an skb through `skb_recv_datagram()`, reports the source address, copies the datagram to userspace with truncation handling, and frees the skb. `pn_backlog_rcv()` queues inbound packets with `sock_queue_rcv_skb()`. `pn_ioctl()` supports `SIOCINQ` and resource add/delete ioctls.

## Dependencies

This file depends on Phonet socket helpers from `socket.c`, common send/routing from `af_phonet.c`, Phonet sockaddr helpers from included headers, and the kernel datagram receive/queueing APIs.

## Integration Points

`af_phonet.c` calls `isi_register()` during Phonet core init, registering this datagram transport in the Phonet protocol table. The generic `phonet_dgram_ops` from `socket.c` dispatches user-facing operations to this proto's methods through `sk->sk_prot`.

## Risks

The transport is thin, so most risks are validation and ownership mistakes. `sendmsg()` must reject unsupported flags and malformed destinations before copying. Receive paths must preserve datagram boundaries and report truncation correctly. Resource ioctls cross into global Phonet resource binding, which has capability and namespace restrictions in `socket.c`.

## Test and Build Signals

Tests should create datagram `AF_PHONET` sockets, bind/autobind ports, send to explicit `sockaddr_pn` destinations, receive source addresses, exercise `MSG_TRUNC` and `MSG_PEEK`, run `SIOCINQ`, and attempt resource add/delete with and without privilege. Build signals include successful linkage with `phonet_dgram_ops`, `pn_skb_send()`, and socket hash helpers.
