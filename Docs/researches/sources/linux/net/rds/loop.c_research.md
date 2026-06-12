# Research: sources/linux/net/rds/loop.c

## Purpose
`loop.c` implements the in-kernel RDS loopback transport used when source and destination are local. It bypasses wire transport by delivering the sending message's embedded incoming object directly to the receive path.

## Important APIs/Data Structures
The file defines the global `rds_loop_transport`, `rds_loop_net_init`, `rds_loop_net_exit`, and `rds_loop_exit`. Internal helpers include `rds_loop_xmit`, `rds_loop_inc_free`, `rds_loop_conn_alloc`, `rds_loop_conn_free`, `rds_loop_conn_path_connect`, and namespace cleanup through `rds_loop_kill_conns`. `struct rds_loop_connection` stores each loopback connection on `loop_conns`.

## Control Flow
Transmit rejects normal fragmentation assumptions with `BUG_ON(hdr_off || sg || off)`, initializes `rm->m_inc`, takes an extra message reference for the embedded incoming object, calls `rds_recv_incoming` with reversed address roles, drops the sent sequence as acked, and releases the incoming reference. Congestion bitmap messages are not delivered through loopback; they directly mark the peer congestion map updated. Exit marks the transport unloading, waits for RCU readers, splices tracked loop connections to a temporary list, and destroys them outside the spinlock.

## Dependencies
This file includes `rds_single_path.h`, `rds.h`, and `loop.h`. It depends on core connection, send, receive, congestion, and per-network namespace APIs declared in `rds.h`.

## Integration Points
Connection selection code can choose `rds_loop_transport` for local destinations. The transport table supplies `.xmit`, `.recv_path`, `.conn_alloc`, `.conn_free`, `.conn_path_connect`, `.inc_copy_to_user`, `.inc_free`, and `.t_unloading`. `recv.c` special-cases loopback by suppressing congestion update transmission for loop sockets.

## Risks
Loopback reuses the outbound `rds_message` as an incoming object, so message/incoming refcount pairing is critical. The transport deliberately skips the generic `rds_send_xmit` flow for receive delivery, so assumptions valid for TCP/IB paths may not apply. Namespace and module exit must destroy only non-passive loopback connections.

## Test/Build Signals
Useful signals include local send/receive tests, congestion bitmap sends to local destinations, namespace teardown tests, and module unload while loopback connections exist. Absence of leaked message refs validates `rds_loop_inc_free`.
