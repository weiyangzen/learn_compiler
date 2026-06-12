# Research: sources/linux/net/sctp/stream_interleave.c

## Purpose
`stream_interleave.c` implements SCTP message interleaving support. It provides alternate stream-interleave operation tables for classic DATA/FORWARD-TSN and RFC 8260 I-DATA/I-FORWARD-TSN, handling MID/FSN assignment, ordered and unordered reassembly, partial delivery, reneging, and skipped-message processing.

## Important APIs/Data Structures
The file exposes `sctp_stream_interleave_init`, which assigns `stream->si` to either `sctp_stream_interleave_0` or `_1`. The operation tables contain callbacks for data-fragment creation, number assignment, validation, ULP event creation, event enqueue, memory reneging, partial delivery, abort, FORWARD-TSN generation, validation, reporting, and handling. Important per-event fields are `stream`, `mid`, `fsn`, `ppid`, `tsn`, and `msg_flags`; important queues are `ulpq->reasm`, `ulpq->reasm_uo`, and `ulpq->lobby`.

## Control Flow
Outbound I-DATA creation builds an empty I-DATA header and `sctp_chunk_assign_mid` stamps all fragments in a datamsg with ordered or unordered MIDs and fragment sequence numbers. Receive validation rejects stale ordered DATA/IDATA by comparing SSN or MID against stream input counters. Ordered interleaved receive stores fragments by stream/MID/FSN, reassembles complete or partial messages, then delivers ordered messages only when the expected MID is reached. Unordered interleaved receive uses separate `reasm_uo` state and can partial-deliver any complete prefix. I-FORWARD-TSN generation summarizes abandoned I-DATA chunks by stream, unordered bit, and MID; receive-side I-FORWARD-TSN skips MIDs, flushes abandoned fragments, and aborts partial delivery where required.

## Dependencies
This file depends on ULP queue/event helpers, chunk builders for DATA/I-DATA/FWD-TSN/I-FWD-TSN, TSN map skip helpers, SCTP stream MID/SSN helpers, socket receive queues, and busy-poll receive metadata updates.

## Integration Points
`stream.c` calls `sctp_stream_interleave_init` when stream capabilities are initialized or changed. `ulpqueue.c` supplies the classic DATA functions used by the non-interleaving ops table. Outqueue PR-SCTP code uses `generate_ftsn`; inbound chunk dispatch uses `validate_*`, `report_ftsn`, and `handle_ftsn`.

## Risks
Fragment ordering is stateful and split across ordered/unordered queues; off-by-one FSN/MID handling can stall delivery or corrupt message boundaries. Partial-delivery aborts must notify userspace without double-freeing queued events. The fixed local skip array in I-FORWARD-TSN generation limits one control chunk to ten skip descriptors before deferring the rest.

## Test/Build Signals
Build requires SCTP interleaving structs and UAPI I-DATA definitions. Tests should cover negotiated and non-negotiated interleaving, fragmented ordered/unordered messages, partial delivery thresholds, PR-SCTP abandonment, I-FORWARD-TSN skip handling, and receive-buffer reneging.
