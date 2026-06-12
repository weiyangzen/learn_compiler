# Research: sources/linux/net/rxrpc/conn_event.c

## Purpose

`conn_event.c` handles connection-level events and packets: abort propagation, security challenge/response processing, delayed final ACK transmission, terminal packet retransmission for previous calls, queued RESPONSE output, and connection attend events from the I/O thread or workqueue.

## Important APIs and Data Structures

- `rxrpc_abort_conn()` marks a connection locally aborted and schedules abort propagation.
- `rxrpc_conn_retransmit_call()` retransmits a cached final ACK or ABORT for the previous call on a channel.
- `rxrpc_process_delayed_final_acks()` sends deferred final ACKs when their short delay expires or when forced.
- `rxrpc_process_connection()` is the workqueue processor for queued connection-level packets/events.
- `rxrpc_input_conn_packet()` handles incoming BUSY, ABORT, CHALLENGE, and RESPONSE packets.
- `rxrpc_input_conn_event()` handles attend-list events in the I/O thread.
- `rxrpc_post_response()` queues the most recent RESPONSE skb for I/O-thread transmission.
- Internal helpers include connection abort state setting, response verification, challenge issue, OOB challenge posting, and call secure notification.

## Control Flow

Abort flow starts with `rxrpc_abort_conn()` or an incoming ABORT. The connection is transitioned to `RXRPC_CONN_ABORTED` with release ordering, `DONT_REUSE` is set, `RXRPC_CONN_EV_ABORT_CALLS` is raised, and attached calls are completed and poked through `rxrpc_abort_calls()`.

Security flow starts with `RXRPC_CONN_EV_CHALLENGE`, which calls the security module's `issue_challenge()`. Incoming CHALLENGE packets are validated, then either posted to userspace as out-of-band work if the socket manages responses, or queued to connection work for automatic response. Incoming RESPONSE packets are queued to work; `rxrpc_process_event()` verifies the response, initializes connection security, transitions service state to `RXRPC_CONN_SERVICE`, and requeues a marked skb to the local I/O queue so `rxrpc_input_conn_event()` can notify all challenged calls as secure.

Final ACK flow is driven by flags `RXRPC_CONN_FINAL_ACK_0..3`. `rxrpc_process_delayed_final_acks()` sends cached final ACKs when due and rearms the connection timer for the earliest remaining one. Previous-call retransmission handles duplicate DATA/ACK traffic using cached channel `last_type`, `last_seq`, and `last_abort`.

`rxrpc_input_conn_event()` is the I/O-thread path for abort-calls events, queued RESPONSE transmission, service-secured notifications, and delayed final ACK checks. `rxrpc_process_connection()` is the workqueue path for queued connection-level skbs.

## Dependencies

The file depends on security callbacks, output helpers for ACK/ABORT/RESPONSE, socket OOB notification, skb queueing and copying, workqueues, timers, local endpoint use counts, connection state locks, peer MTU data, and call completion/poke helpers.

## Integration Points

`io_thread.c` dispatches connection-level packets to `rxrpc_input_conn_packet()` and attend-list work to `rxrpc_input_conn_event()`. `conn_client.c` schedules delayed final ACKs and may force them when unbundling. `call_accept.c` raises challenge events for unsecured service connections. Security modules provide challenge, response, verification, and clear callbacks. Userspace challenge management integrates through OOB recvmsg/sendmsg support.

## Risks

Connection abort state must publish abort code/error before state readers observe `RXRPC_CONN_ABORTED`. Challenge packets can be handled by userspace or automatically, so refs in `sp->chall.conn` must be balanced exactly. RESPONSE replacement keeps only the latest challenge response; ordering by challenge serial must remain correct. Final ACK timers race with channel reuse and unbundling. Terminal retransmission must not answer PING_RESPONSE ACKs or packets for a newer call. Security state transitions must avoid notifying calls before the connection is truly secure.

## Test and Build Signals

Signals include successful rxkad/rxgk service challenge-response, userspace-managed challenge OOB delivery, connection ABORT completing all active calls, retransmission of final ACK/ABORT for duplicate previous-call traffic, forced final ACK processing during client connection discard, and no stale `tx_response` leaks on connection destruction. Lockdep and refcount builds should cover concurrent challenge, abort, and teardown.
