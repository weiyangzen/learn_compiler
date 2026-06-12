# Research: sources/linux/net/llc/af_llc.c

## Purpose
This file implements the PF_LLC socket user interface. It supports LLC class one datagram sockets and LLC type 2 stream sockets, including bind, autobind, connect, listen, accept, send/receive, shutdown, socket options, and module registration.

## Important APIs/data structures
The protocol state is stored in `struct llc_sock`, allocated through `llc_sk_alloc()` using `llc_proto`. Socket operations are defined in `llc_ui_ops`; family registration uses `llc_ui_family_ops`. Addressing uses `struct sockaddr_llc`, `struct llc_addr`, local SAP state, device references, and dynamic SAP tracking via `llc_ui_sap_last_autoport` and `llc_ui_sap_link_no_max`. Ancillary receive metadata uses `struct llc_pktinfo` and `LLC_OPT_PKTINFO`.

## Control flow
`llc_ui_create()` validates capabilities, namespace, and socket type before allocating a socket. `llc_ui_bind()` resolves a device and SAP, opens or finds the SAP, checks address conflicts, stores the local address, and attaches the socket to the SAP. `llc_ui_autobind()` performs similar setup with a dynamically allocated SAP for connect/send paths. Stream `connect()` autobinds if needed, stores the peer address, sends a SABME through `llc_establish_connection()`, and waits for state change. `listen()` marks a bound stream socket as listening; `accept()` dequeues a child socket from the receive queue and grafts it onto the new socket.

`sendmsg()` allocates an skb with link-layer and LLC header space, copies user data, and sends UI, TEST, XID, or connected I-frame data according to socket type and sockaddr flags. `recvmsg()` handles stream sequencing, datagram one-packet reads, `MSG_PEEK`, blocking waits, sender address return, and optional packet-info cmsgs. `release()` sends DISC when needed, waits for disconnect, removes the socket from its SAP, drops device references, orphans the socket, and frees LLC state. Module init registers the proto, station, proc/sysctl hooks, PF_LLC family, and LLC packet handlers.

## Dependencies
This file depends on LLC SAP, PDU, connection, station, proc, sysctl, and packet-handler APIs from the rest of `net/llc`. It also uses netdevice lookup/reference tracking, Ethernet address helpers, socket wait queues, skbuff data-copying, capability checks, and TCP-style socket state constants.

## Integration points
Userspace reaches this module through `socket(PF_LLC, SOCK_DGRAM/SOCK_STREAM, ...)` and normal socket operations. The LLC core delivers packets to SAP and connection handlers registered during init. Connection state-machine actions and events drive stream connection establishment, flow control, and disconnect handling behind the socket API.

## Risks
The implementation is restricted to `init_net`; namespace behavior returns `-EAFNOSUPPORT`. Device and SAP references must be balanced across bind, autobind, release, and error paths. `sendmsg()` drops and reacquires the socket lock around skb allocation, then revalidates device/header assumptions; missing revalidation would race with teardown or option changes. Stream receive sequence handling and `MSG_PEEK` can race with concurrent readers. Dynamic SAP allocation can exhaust the limited SAP space.

## Test/build signals
Tests should cover capability rejection, namespace rejection, datagram bind/send/receive, stream connect/listen/accept/shutdown, autobind, dynamic SAP exhaustion, send paths for UI/TEST/XID/I frames, `MSG_PEEK`, ancillary packet info, getsockopt/setsockopt bounds, module init failure unwinding, and release after partial connection setup.
