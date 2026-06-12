# Research: sources/linux/net/sctp/outqueue.c

## Purpose

`outqueue.c` implements the SCTP association outqueue. It schedules outbound DATA and control chunks, chooses transports, flushes packets, handles retransmission, processes SACKs, manages PR-SCTP abandoned chunks, updates congestion-control state, and generates FORWARD TSN chunks.

## Important APIs/Data Structures

- `struct sctp_outq` owns unsent DATA (`out_chunk_list` plus stream scheduler queues), control chunks, retransmit, sacked, and abandoned lists, plus accounting such as `out_qlen`, `outstanding_bytes`, and `fast_rtx`.
- `sctp_outq_init()`, `sctp_outq_teardown()`, and `sctp_outq_free()` initialize and clean all queue categories.
- `sctp_outq_tail()` queues DATA or control chunks and flushes unless corked.
- `sctp_outq_uncork()` flushes deferred chunks.
- `sctp_retransmit_mark()` and `sctp_retransmit()` move eligible transmitted chunks to retransmit and apply retransmission-reason side effects.
- `sctp_outq_sack()` processes SACKs, updates ack state, rwnd, congestion windows, timers, and PR-SCTP forward progress.
- `sctp_generate_fwdtsn()` creates FORWARD TSN or I-FORWARD-TSN advancement work for abandoned chunks.
- `struct sctp_flush_ctx` carries the active flush transport, packet, association, transport send-ready list, and GFP mode.

## Control Flow

Normal send starts in `sctp_outq_tail()`. DATA chunks enter the stream scheduler and unsent list; control chunks enter `control_chunk_list`. `sctp_outq_flush()` sends control chunks first as required by SCTP bundling rules, then retransmitted DATA, then new DATA, and finally transmits all non-empty transport packets.

Control flush chooses a transport, handles singleton rules for INIT, INIT-ACK, and SHUTDOWN-COMPLETE, and treats response chunks as one-packet work. DATA flush checks association state, drains retransmit first, applies max-burst limits, pulls chunks from the scheduler, skips abandoned chunks, blocks closed streams, appends chunks to packets, accounts ordered/unordered sends, moves sent chunks to the selected transport's transmitted list, and resets T3 timers.

SACK processing runs `sctp_check_transmitted()` over retransmit and each transport transmitted queue. It marks newly acked TSNs, computes RTT samples, raises cwnd, clears error counters, restarts or stops T3 timers, moves cumulatively acked chunks to the sacked list, handles reneging, then calls `sctp_mark_missing()` for fast retransmit qualification. It also updates `unack_data`, peer rwnd, zero-window state, and PR-SCTP forward TSN generation.

## Dependencies

This file depends on SCTP stream schedulers, packet transmission from `output.c`, transport congestion/RTO helpers, association/peer state, SCTP stats, timers, PR-SCTP policy helpers, and tracepoints from `trace/events/sctp.h`.

## Integration Points

- Called by state-machine actions when chunks are created for send.
- Uses `sctp_packet_*` APIs from `output.c` to bundle and transmit.
- Receives SACK chunks from receive/state-machine processing after `inqueue.c`.
- Interacts with ICMP PMTU handling through `sctp_retransmit(..., SCTP_RTXR_PMTUD)`.
- Uses stream scheduler callbacks for DATA dequeue, unscheduling, and FORWARD TSN generation.

## Risks

The file is dense with accounting invariants. `outstanding_bytes`, per-transport `flight_size`, peer `rwnd`, `out_qlen`, stream scheduler state, and chunk list membership must remain synchronized across normal send, retransmit, SACK, reneging, and abandonment paths. Timer reference holds must be balanced. Fast retransmit and CACC logic can regress congestion behavior if TSN ordering or transport association is mishandled. PR-SCTP pruning can incorrectly free or advance messages if fragment boundaries are mishandled.

## Test/Build Signals

Test signals include SACK gap-ack behavior, cumulative ack advancement, fast retransmit after three missing reports, T3 timeout retransmission, PMTU retransmission, zero-window probing, PR-SCTP abandonment and FORWARD TSN generation, stream reset/closed-stream blocking, multipath transport failover, and `/proc/net/sctp/snmp` counters for T3, PMTUD, fast retransmit, ordered/unordered output, and control chunks.
