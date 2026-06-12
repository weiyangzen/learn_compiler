# Research: sources/linux/net/iucv/af_iucv.c

## Purpose
Implements AF_IUCV sockets for S/390, supporting classic z/VM IUCV transport and HiperSockets transport. It provides stream/seqpacket socket operations, connection setup/listen/accept, send/receive, shutdown, socket options, IUCV callbacks, HiperSockets packet receive, netdevice notifications, and module registration.

## Important APIs/Data Structures
- `iucv_proto`, `iucv_sock_ops`, and `iucv_sock_family_ops` register the PF_IUCV socket family.
- `struct iucv_sock` state is accessed through `iucv_sk()`, including path, names, user IDs, queues, counters, transport type, HiperSockets device, and message limits.
- `iucv_sk_list` is the global socket list used for bind uniqueness and inbound connection lookup.
- `af_iucv_handler` registers classic IUCV callbacks for path pending/complete/severed/message pending/message complete/quiesced.
- `iucv_packet_type` receives `ETH_P_AF_IUCV` frames for HiperSockets.
- Socket operations include `iucv_sock_bind()`, `iucv_sock_connect()`, `iucv_sock_listen()`, `iucv_sock_accept()`, `iucv_sock_sendmsg()`, `iucv_sock_recvmsg()`, `iucv_sock_shutdown()`, and option handlers for `SO_IPRMDATA_MSG`, `SO_MSGLIMIT`, and `SO_MSGSIZE`.

## Control Flow
Module init discovers the z/VM userid when running under VM with IUCV, registers the proto and socket family, optionally registers the IUCV handler, registers a netdevice notifier, and adds the HiperSockets packet type. Bind chooses classic IUCV when the local userid matches and `pr_iucv` exists, otherwise scans netdevices for a matching HiperSockets permanent address. Connect either sends a HiperSockets SYN control frame or allocates an IUCV path and calls `path_connect()`, then waits for connected or disconnect state. Listen/accept use an accept queue of child sockets.

Send validates state and flags, processes IUCV control messages, allocates an skb sized for either HiperSockets header headroom or classic IUCV direct/buffer-list transfer, waits below message limit, tags the message, then sends through `afiucv_hs_send()` or `pr_iucv->message_send()`. Receive dequeues skbs, supports partial stream reads, marks seqpacket truncation/EOR, emits target-class cmsg metadata, drains backlog and saved IUCV message queues, and sends HiperSockets window updates when needed. Classic IUCV callbacks create child sockets, complete connections, queue received messages, complete transmitted skbs, and handle remote shutdown. HiperSockets receive decodes the transport header, looks up sockets by source/destination names, and dispatches SYN/SYNACK/SYNFIN/FIN/WIN/data/shutdown frames.

## Dependencies
Depends on S/390 machine checks, EBCDIC conversion, CP command `QUERY USERID`, low-level IUCV interface exports when available, HiperSockets netdevices carrying `ETH_P_AF_IUCV`, Linux socket/skbuff/filter/security APIs, netdevice notifier infrastructure, and module/proto registration.

## Integration Points
Classic transport integrates through `iucv_if` exported by `iucv.c`. HiperSockets transport integrates with netdevice transmit/receive via `dev_queue_xmit()`, `dev_add_pack()`, and `register_netdevice_notifier()`. User space sees PF_IUCV sockets with stream or seqpacket semantics, IUCV socket options, cmsg target class metadata, and standard poll/shutdown behavior.

## Risks
The implementation has complex state transitions across socket locks, bottom-half callback locks, global socket-list locks, and skb queues. Message-limit accounting differs between classic IUCV and HiperSockets and can deadlock or overrun if counters drift. HiperSockets control frames reuse data skbs and must manage device references, MTU trimming, EBCDIC conversions, and shutdown windows carefully. The local snapshot includes duplicated statements such as double receive-queue purge, repeated `if (level != SOL_IUCV)`, and a duplicate `break`, which are source-quality/build risks.

## Test/Build Signals
Build signals are S390 `CONFIG_AFIUCV` with and without `CONFIG_IUCV`, plus HiperSockets headers/devices. Runtime signals include PF_IUCV stream and seqpacket bind/connect/listen/accept, classic IUCV message send/receive and shutdown, HiperSockets SYN/SYNACK/data/WIN/FIN flows, socket options, cmsg target class delivery, poll behavior, netdevice down handling, and module unload with no leaked sockets or device references.
