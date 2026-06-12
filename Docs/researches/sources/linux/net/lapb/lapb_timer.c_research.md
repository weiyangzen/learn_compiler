# Research: sources/linux/net/lapb/lapb_timer.c

## Purpose
This file implements LAPB T1 and T2 timer management. T1 handles connection, disconnection, retransmission, and frame-reject retries; T2 delays acknowledgments so they can be piggybacked or sent as RR responses.

## Important APIs/data structures
Public helpers include `lapb_start_t1timer()`, `lapb_start_t2timer()`, `lapb_stop_t1timer()`, `lapb_stop_t2timer()`, and `lapb_t1timer_running()`. Timer callbacks are `lapb_t1timer_expiry()` and `lapb_t2timer_expiry()`. Important control block fields include `t1timer`, `t2timer`, `t1timer_running`, `t2timer_running`, `t1`, `t2`, `n2`, `n2count`, `state`, and condition flags.

## Control flow
Starting a timer deletes any prior instance, assigns the callback and expiry, marks the timer running, and adds it. T2 expiry checks for a real pending acknowledgment, clears the ACK-pending condition, and sends an RR timeout response. T1 expiry branches by state: disconnected DCE sends DM until retry exhaustion before starting establishment; awaiting connection retransmits SABM/SABME or times out; awaiting release retransmits DISC or confirms timeout; connected state requeues and retransmits I frames or disconnects on retry exhaustion; frame-reject state retransmits FRMR or disconnects on timeout. Most successful retry paths restart T1.

## Dependencies
The timers depend on kernel timer APIs, jiffies, bottom-half spin locking, and LAPB helpers from the input/output/subroutine/interface files for control transmission, queue clearing, requeueing, link establishment, and disconnect callbacks.

## Integration points
`lapb_iface.c`, `lapb_in.c`, and `lapb_out.c` start and stop these timers during link establishment, acknowledgments, disconnects, and carrier changes. Timer callbacks feed back into the same state machine by invoking transmit and notification helpers while holding the LAPB lock.

## Risks
Timer callbacks race with stop/restart and unregister paths, so the running flags and `timer_pending()` checks must remain consistent. Retry-count comparisons determine whether the protocol recovers or disconnects; off-by-one changes affect interoperability. Callbacks run in timer context and must not sleep.

## Test/build signals
Tests should cover T1 and T2 start/stop behavior, T2 delayed acknowledgment, T1 retries and timeout in every LAPB state, DCE disconnected behavior, unregister with active timers, and retransmission of queued I frames after T1 expiry.
