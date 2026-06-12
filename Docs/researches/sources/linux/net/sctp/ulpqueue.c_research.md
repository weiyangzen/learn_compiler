# Research: sources/linux/net/sctp/ulpqueue.c

## Purpose
`ulpqueue.c` implements the classic SCTP DATA upper-layer protocol queue. It reassembles fragmented DATA by TSN, orders complete messages by stream SSN, manages partial delivery, handles receive-buffer reneging, processes FORWARD-TSN skips, and delivers skb event lists to socket receive queues.

## Important APIs/Data Structures
Public APIs include `sctp_ulpq_init`, `sctp_ulpq_flush`, `sctp_ulpq_free`, `sctp_ulpq_tail_data`, `sctp_clear_pd`, `sctp_ulpq_tail_event`, `sctp_make_reassembled_event`, `sctp_ulpq_reasm_flushtsn`, `sctp_ulpq_skip`, `sctp_ulpq_renege_list`, `sctp_ulpq_partial_delivery`, `sctp_ulpq_renege`, and `sctp_ulpq_abort_pd`. Main queues are `ulpq->reasm`, `ulpq->reasm_uo`, `ulpq->lobby`, and socket-level `pd_lobby`.

## Control Flow
Incoming DATA is converted to an ulpevent, annotated with SSN and PPID, reassembled if fragmented, ordered if required, and delivered to the socket if subscription and shutdown state allow it. Reassembly stores fragments sorted by TSN and detects complete sequences from FIRST through LAST. If partial delivery thresholds are reached, a prefix can be delivered before end-of-record and the association enters partial-delivery mode. Ordering stores out-of-order complete messages by stream/SSN and drains them when the expected SSN arrives or is skipped by FORWARD-TSN. Reneging frees queued events above the cumulative TSN to make room and marks TSNs unseen again.

## Dependencies
The file depends on `ulpevent.c` constructors/freeing, TSN map helpers, SCTP stream SSN helpers, socket receive queues, busy-poll metadata, skb fragment lists, and PR-SCTP FORWARD-TSN logic.

## Integration Points
`stream_interleave.c` references the classic queue functions in the non-interleaving operation table. SCTP inbound chunk processing calls `sctp_ulpq_tail_data`, while PR-SCTP calls flush/skip paths. Socket read completion calls `sctp_clear_pd` to resume queued delivery.

## Risks
Partial delivery changes socket-wide and association-local state; incorrect clear/abort handling can deadlock delivery or reorder messages. `sctp_make_reassembled_event` manipulates skb frag lists and cloned skbs, so ownership and unlink ordering are sensitive. Reneging must not clear TSNs at or below cumulative ACK.

## Test/Build Signals
Tests should cover fragmented in-order and out-of-order DATA, unordered messages, partial delivery threshold/clear/abort, FORWARD-TSN skip, receive-buffer reneging, shutdown filtering, subscription filtering, and skb fragment accounting.
