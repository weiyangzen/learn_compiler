# Research: sources/linux/net/nfc/llcp_sock.c

## Purpose

`llcp_sock.c` exposes LLCP through Linux NFC sockets. It implements bind, listen, accept, connect, sendmsg, recvmsg, poll, release, socket allocation/destruction, raw socket binding, and protocol registration for `NFC_SOCKPROTO_LLCP`.

## Important APIs and Data Structures

- Socket operations include `llcp_sock_bind()`, `llcp_raw_sock_bind()`, `llcp_sock_listen()`, `llcp_sock_accept()`, `llcp_sock_connect()`, `llcp_sock_sendmsg()`, `llcp_sock_recvmsg()`, `llcp_sock_poll()`, `llcp_sock_getname()`, and `llcp_sock_release()`.
- Accept helpers: `nfc_llcp_accept_enqueue()`, `nfc_llcp_accept_unlink()`, and `nfc_llcp_accept_dequeue()`.
- Allocation/registration APIs: `nfc_llcp_sock_alloc()`, `nfc_llcp_sock_free()`, `nfc_llcp_sock_init()`, and `nfc_llcp_sock_exit()`.
- `llcp_sock_ops` handles stream/seqpacket/datagram LLCP sockets; `llcp_rawsock_ops` handles raw receive sockets.

## Control Flow

Bind validates AF_NFC sockaddr data, resolves the NFC device and LLCP local, copies the service name, reserves an SDP SAP, links the socket, and transitions to `LLCP_BOUND`. Listen transitions bound stream/seqpacket sockets to `LLCP_LISTEN`. Connect validates DSAP or service name, checks DEP link state, reserves a local SAP if needed, queues CONNECT or SDP work, waits for state transition unless nonblocking, and updates socket state.

Sendmsg chooses I-frame sending for connected stream/seqpacket sockets or UI-frame sending for datagram sockets. Recvmsg dequeues from `sk_receive_queue`, copies data to userspace, and reports LLCP addressing metadata. Release sends DISC for connected/listening sockets, unlinks from local lists, releases SAPs, orphans the socket, and drops references.

## Dependencies

The file depends on `llcp.h`, local NFC definitions, Linux socket infrastructure, poll/wait queues, signal handling, user message copy helpers, capabilities for raw sockets, and LLCP command/core APIs.

## Integration Points

It registers the LLCP protocol with `nfc_proto_register()`, allowing AF_NFC socket creation. It relies on `llcp_core.c` for local lookup, SAP management, accept queues, and socket lists, and on `llcp_commands.c` for CONNECT, DISC, I, UI, and control PDU generation.

## Risks

Socket state transitions span lock_sock, rwlocks, device locks, and blocking waits; incorrect ordering can deadlock or expose stale state. Service-name allocation and local/device references must be unwound on every bind/connect error path. Raw sockets require `CAP_NET_RAW` but still share receive queues with core mirroring. Release of listening sockets must clean accepted children without losing DISC frames.

## Test and Build Signals

Signals include socket creation for stream, datagram, seqpacket, and raw types; permission failure for unprivileged raw sockets; bind/listen/accept/connect behavior in blocking and nonblocking modes; send/recv metadata correctness; poll readiness transitions; and clean reference release when sockets close during MAC-down or device unregister.
