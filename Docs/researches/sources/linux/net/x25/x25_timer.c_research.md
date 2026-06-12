# Research: sources/linux/net/x25/x25_timer.c

## Purpose

`x25_timer.c` owns per-socket heartbeat and protocol timers for delayed acknowledgements, call setup, reset setup, clear setup, receive-buffer recovery, and deferred socket destruction.

## Important APIs/Data Structures

- `x25_init_timers()` initializes `x25->timer` and the socket heartbeat timer.
- `x25_start_heartbeat()`/`x25_stop_heartbeat()` manage the 5-second heartbeat.
- `x25_start_t2timer()`, `x25_start_t21timer()`, `x25_start_t22timer()`, and `x25_start_t23timer()` arm protocol timers.
- `x25_display_timer()` reports remaining protocol timer ticks.
- `x25_timer_expiry()` and `x25_heartbeat_expiry()` are timer callbacks.

## Control Flow

The heartbeat checks state 0 for dead listening sockets awaiting destruction and state 3 for receive-buffer busy recovery, then restarts itself. The protocol timer callback dispatches by X.25 state: in connected state it sends a delayed acknowledgement when pending; in call setup or reset wait it sends clear request and starts T23; in clear wait it disconnects with timeout. If the socket is owned by user context, the timer defers or restarts T2 where appropriate.

## Dependencies

The file depends on Linux timers, jiffies, socket bottom-half locking, socket ownership checks, X.25 state constants, `x25_write_internal()`, `x25_enquiry_response()`, `x25_disconnect()`, `x25_check_rbuf()`, and deferred destroy from `af_x25.c`.

## Integration Points

`af_x25.c` initializes timers for new sockets and starts heartbeat/T21 on connect. `x25_in.c` starts T2/T22/T23 based on receive state. `x25_out.c` stops timers after transmit/ack responses. Proc output reads `x25_display_timer()`.

## Risks

Timer callbacks run asynchronously and must respect socket locking and ownership. State-driven timer interpretation means wrong state transitions can turn one timeout into the wrong protocol action. Heartbeat-based destruction delays cleanup of some dead sockets.

## Test/Build Signals

Signals include T2 delayed RR/RNR behavior, T21/T22 fallback to clear request, T23 timeout disconnect, heartbeat receive-buffer recovery, deferred destruction of dead listen children, and correct remaining timer values in `/proc/net/x25/socket`.
