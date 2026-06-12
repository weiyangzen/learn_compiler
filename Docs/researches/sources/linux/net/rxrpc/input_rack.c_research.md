# Research: sources/linux/net/rxrpc/input_rack.c

## Purpose

`input_rack.c` implements RxRPC's RACK-TLP loss detection logic based on RFC 8985-style algorithms. It updates RACK state from ACKed packets, detects reordering and loss, arms RACK/TLP/RTO timers, sends tail-loss probes, and marks packets lost for retransmission.

## Important APIs and Data Structures

- `rxrpc_input_rack_one()` updates RACK state for one newly ACKed segment.
- `rxrpc_input_rack()` applies RACK updates for a bitmap of newly ACKed segments.
- `rxrpc_rack_detect_loss_and_arm_timer()` scans for losses and arms a reordering timer when loss cannot yet be declared.
- `rxrpc_tlp_calc_pto()` computes the probe timeout bounded by RTO.
- `rxrpc_tlp_send_probe()` sends new data or retransmits the highest transmitted packet as a tail-loss probe.
- `rxrpc_tlp_process_ack()` interprets ACKs of TLP probes.
- `rxrpc_rack_timer_expired()` handles RACK reorder, TLP PTO, and RTO timer modes.
- Internal state includes txqueue `segment_acked`, `segment_lost`, `segment_retransmitted`, `segment_xmit_ts`, call `rack_*`, `tlp_*`, RTT, and Tx counters.

## Control Flow

ACK processing in `input.c` calls `rxrpc_input_rack_one()` or `rxrpc_input_rack()` for newly hard or soft ACKed packets. These functions update the most recent delivered transmission timestamp and RTT, clear lost state for delivered packets, and detect reordering when a retransmitted older sequence is ACKed after a higher one.

After congestion management, `rxrpc_rack_detect_loss_and_arm_timer()` calls `rxrpc_rack_detect_loss()`. That updates the reordering window, scans unacked/nacked txqueue segments up to `tx_transmitted`, compares each segment's transmit time to the latest RACK delivered packet plus RTT/reordering window, and either marks the segment lost or returns a remaining timeout. A remaining timeout arms the call RACK timer in reorder mode.

When PTO expires, `rxrpc_tlp_send_probe()` checks that something remains unacked and no current probe is outstanding. It sends one new packet if unsent data and window space exist, otherwise retransmits the highest transmitted DATA packet. If data remains in flight it arms an RTO timer. ACKs later call `rxrpc_tlp_process_ack()` to clear probe state when new data is delivered, duplicate ACKs identify loss, the hard ACK passes the probe, or the probe itself is ACKed.

When RTO expires, `rxrpc_rack_mark_losses_on_rto()` marks the lowest unacked segment and any segments older than the RACK deadline lost.

## Dependencies

The file depends on Tx queue layout from `ar-internal.h`, sequence comparison helpers, `ktime` arithmetic, RTT/RTO backoff from `rtt.c`, DATA transmission/retransmission from `call_event.c`, ACK summaries from `input.c`, and tracepoints for RACK/TLP state.

## Integration Points

`input.c` feeds ACK effects into this file. `call_event.c` checks `call->rack_timo_at` and invokes `rxrpc_rack_timer_expired()` from the call event loop. `output.c` computes and arms TLP PTO after transmission. Lost bits set here are consumed by `rxrpc_resend()` in `call_event.c`.

## Risks

RACK depends on precise timestamp and sequence ordering. `UINT_MAX` is used as a sentinel for lost timestamps, so callers must not treat it as a real transmit timestamp. Counters `tx_nr_lost` and `tx_nr_resent` must be updated exactly when bits flip. Reordering-window adaptation uses RxRPC duplicate ACK semantics as a DSACK approximation, which may not perfectly distinguish duplicate original packets from duplicate retransmissions. PTO/RTO timer mode must be synchronized with the shared call RACK timer so one mode does not accidentally handle another mode's expiry.

## Test and Build Signals

Signals include traceable loss marking after reordered ACKs, no loss marking while still inside the reordering window, TLP sending new data when possible, TLP retransmitting the tail when no new data can be sent, probe state clearing on ACK, RTO marking unacked packets lost, and retransmission by `call_event.c` after lost bits are set. Packet loss and reordering injection are the most useful runtime validation.
