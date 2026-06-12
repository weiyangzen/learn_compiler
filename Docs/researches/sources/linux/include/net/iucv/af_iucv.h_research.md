# Research: sources/linux/include/net/iucv/af_iucv.h

## Purpose
This header defines the AF_IUCV socket-layer data structures for Linux on s390/zSeries. It bridges kernel sockets, IUCV paths/messages, and optional HiperSockets transport framing.

## Important APIs and Data Structures
The socket state enum covers connected, open, bound, listen, disconnecting, closing, and closed states. `struct sockaddr_iucv` is the AF_IUCV address with user ID and application name fields. `struct sock_msg_q` stores queued IUCV messages per socket. `struct af_iucv_trans_hdr` is the packed HiperSockets transport header carrying handshake/window flags, source/destination node/user/app identifiers, and embedded `struct iucv_message`.

`struct iucv_sock` embeds `struct sock` and adds source/destination IDs, accept queue, parent/path, HiperSockets device, send/backlog queues, message queue, message limits, counters, transport selector, and TX notification callback. `struct iucv_skb_cb` defines skb control-buffer fields for target class, tag, and receive offset.

## Control Flow
Socket setup binds local identity, connects or listens through IUCV paths, queues pending accepted sockets, and exchanges messages via `struct iucv_message`. For HiperSockets transport, skb network header points to `af_iucv_trans_hdr`, and `iucv_trans_hdr()` provides typed access. TX completion or delayed failure is reported through the socket `sk_txnotify()` callback using `enum iucv_tx_notify`.

## Dependencies
The header depends on s390 types/byte order, Linux lists, poll/socket definitions, sk_buff users, netdevices for HiperSockets, and the base IUCV API in `net/iucv/iucv.h`.

## Integration Points
AF_IUCV socket implementation files use this for bind/connect/listen/send/receive state. The base IUCV path/message layer supplies path operations, while HiperSockets paths use the transport header and device pointer. Socket options such as `SO_IPRMDATA_MSG`, `SO_MSGLIMIT`, `SO_MSGSIZE`, and control message `SCM_IUCV_TRGCLS` expose IUCV-specific behavior.

## Risks
Many identity fields are fixed-size, non-NUL-oriented protocol fields, so string handling must avoid overrun or unintended termination assumptions. `IUCV_SKB_CB()` consumes skb control-buffer space and must not conflict with other layers. TX notifications can be delayed and interleaved with pending states, so state machines must handle both immediate and delayed outcomes.

## Test and Build Signals
Signals include s390 AF_IUCV builds, bind/connect/listen/accept socket tests, IUCV and HiperSockets transports, message limit option behavior, target-class ancillary data, delayed TX notification handling, and clean disconnect/close timeouts.
