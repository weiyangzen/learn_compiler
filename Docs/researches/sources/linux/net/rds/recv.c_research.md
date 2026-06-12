# Research: sources/linux/net/rds/recv.c

## Purpose
`recv.c` implements core RDS receive queueing and userspace receive delivery. It owns incoming-message refcounts, socket receive-buffer congestion accounting, extension header processing, multipath handshake processing, recvmsg control messages, notification queues, and receive-queue cleanup.

## Important APIs/Data Structures
Key APIs are `rds_inc_init`, `rds_inc_path_init`, `rds_inc_put`, `rds_recv_incoming`, `rds_notify_queue_get`, `rds_recvmsg`, `rds_clear_recv_queue`, `rds_inc_info_copy`, and `rds6_inc_info_copy`. Important data structures include `struct rds_incoming`, `struct rds_sock`, `struct rds_conn_path`, receive queues, notifier queues, congestion masks, and RDS header extension records.

## Control Flow
Transports initialize incoming objects and call `rds_recv_incoming` for complete messages. The core drops old retransmitted sequence numbers, handles ping and handshake messages, parses RDMA-related extensions, looks up the bound destination socket, accounts receive-buffer bytes, queues the incoming object, and wakes readers. `rds_recvmsg` prioritizes RDMA/error notifications and congestion updates, waits for an incoming message if necessary, copies payload via the transport `.inc_copy_to_user`, handles `MSG_PEEK` and truncation, emits cmsgs, fills peer address, and releases refs. Cleanup removes queued messages and reverses receive-buffer accounting.

## Dependencies
This file includes `rds.h` and uses message extension parsing from `message.c`, RDMA unuse from `rdma.c`, transport callbacks from `struct rds_transport`, socket lookup from bind code, send pong/drop helpers, congestion map helpers, and RDS info copying from `info.c`.

## Integration Points
IB receive completion delivers assembled messages here; loopback transmit delivers embedded messages here. Userspace `recvmsg` reaches transport-specific payload copy through `.inc_copy_to_user`. RDMA completion and congestion notifications are delivered as control messages from queues maintained in `struct rds_sock`.

## Risks
Receive queue races with socket release and concurrent `recvmsg` are controlled by `rs_recv_lock` and incoming refcounts; mistakes can cause use-after-free or double dequeue. Fragment loss is not explicitly detectable in the wire header, so transports must preserve ordered complete-message delivery. Multipath handshake state changes can reset sequence tracking and mark retransmit messages for flush.

## Test/Build Signals
Useful tests include normal recv, `MSG_PEEK`, nonblocking timeout, truncation, IPv4-mapped and IPv6 peer names, timestamp and RX trace cmsgs, RDMA destination cmsgs, zerocopy completion cmsgs, congestion notifications, ping/pong handshake, and socket close while messages are queued. Runtime counters such as drop-old-seq, drop-no-sock, queued, delivered, and deliver-raced indicate behavior.
