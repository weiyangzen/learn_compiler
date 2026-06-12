# Research: sources/linux/net/rxrpc/call_event.c

## Purpose

`call_event.c` is the call event engine. It processes queued call packets, call timers, delayed ACKs, keepalive pings, retransmission requests, RACK-TLP timer expiry, abort requests, and fresh DATA transmission opportunities from the rxrpc I/O thread.

## Important APIs and Data Structures

- `rxrpc_propose_ping()` schedules a future PING ACK.
- `rxrpc_propose_delay_ACK()` schedules a delayed ACK based on SRTT or the soft ACK delay.
- `rxrpc_resend_tlp()` retransmits the highest transmitted DATA packet as a tail-loss probe.
- `rxrpc_transmit_some_data()` sends fresh data while the call state and Tx window allow it.
- `rxrpc_input_call_event()` is the main per-call event loop invoked by `rxrpc_io_thread()`.
- Internal helpers include `rxrpc_retransmit_data()`, `rxrpc_resend()`, `rxrpc_begin_service_reply()`, `rxrpc_close_tx_phase()`, `rxrpc_transmit_fresh_data()`, and `rxrpc_send_initial_ping()`.
- Key state lives in `struct rxrpc_call`: `rx_queue`, `events`, timer deadlines, Tx queue pointers, congestion window, ACK reason fields, RACK/TLP fields, and completion flags.

## Control Flow

`rxrpc_input_call_event()` first handles lockless abort requests by reading `call->send_abort`; if set, it completes and sends an abort. It then drains `call->rx_queue`, discarding packets for complete calls or error-marked packets, and passes normal packets to `rxrpc_input_call_packet()`. After each drain pass it checks the RACK timer and invokes `rxrpc_rack_timer_expired()` when due.

Once packets are consumed, the function evaluates call deadlines: expected receive timeout, service request idle timeout, hard call timeout, delayed ACK, scheduled ping, and keepalive ping. Expired receive or hard timers abort the call as timeout or reset. ACK and ping timers send the appropriate ACK packet. It then handles initial service pings, tries fresh DATA transmission, degrades congestion state after ACK reception, sends lost-ACK pings, resends packets marked lost, sends idle ACKs, and sends additional ACKs when too many received packets are unacked.

Before returning, incomplete calls recompute the nearest active deadline and reduce the call timer or repoke the call if already overdue. Complete calls delete the timer, disconnect from the connection if needed, and free per-call crypto state. Incomplete calls may also trigger PMTU probes after receiving packets from a peer that advertises PMTUD.

## Dependencies

This file depends on call state definitions from `ar-internal.h`, output helpers for ACKs/DATA/ABORTs/PMTUD probes, RACK-TLP helpers from `input_rack.c`, packet parsing from `input.c`, connection disconnection from `conn_object.c`, client exposure from `conn_client.c`, RTT backoff from `rtt.c`, txbuf tracing, timers, skb queues, and rxrpc statistics.

## Integration Points

The I/O thread invokes `rxrpc_input_call_event()` for calls on `local->call_attend_q`. Timers call `rxrpc_poke_call()` in `call_object.c`, which schedules this event loop. Sendmsg paths fill Tx queues and rely on `rxrpc_transmit_some_data()` to decant buffers to output. ACK processing in `input.c` marks loss state that `rxrpc_resend()` retransmits here. Connection teardown is triggered when this loop observes completion.

## Risks

Timer ordering and state transitions are fragile. Sending DATA before a client call is exposed must call `rxrpc_expose_client_call()` exactly once. Service replies must cancel delayed request ACKs when the reply starts. `rxrpc_transmit_fresh_data()` assumes send queue publication is ordered by `send_top` acquire reads. RACK timer expiry and retransmission interact with congestion counters; stale lost bits can duplicate sends or underflow counters. Completion handling must avoid disconnecting twice and must free security crypto exactly once.

## Test and Build Signals

Signals include successful transfer of multi-packet client requests and service replies, delayed ACK behavior, initial service PINGs, keepalive PINGs on idle calls, timeout aborts, retransmission of lost packets, TLP probe retransmission, and correct wakeups when Tx window space opens. Tests should exercise `RXRPC_CALL_CLIENT_SEND_REQUEST`, `CLIENT_AWAIT_REPLY`, `SERVER_ACK_REQUEST`, `SERVER_SEND_REPLY`, and completion paths under packet loss/delay injection, with tracing showing timer restart/cancel events and no stuck calls.
