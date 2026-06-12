# Research: sources/linux/net/sctp/tsnmap.c

## Purpose
`tsnmap.c` tracks received SCTP Transmission Sequence Numbers for an association peer. It maintains the cumulative TSN ACK point, maximum TSN seen, duplicate/gap information, gap-ack block generation, skip handling for FORWARD-TSN, and reneging support.

## Important APIs/Data Structures
The main object is `struct sctp_tsnmap`, with `tsn_map` bitmap, `len`, `base_tsn`, `cumulative_tsn_ack_point`, `max_tsn_seen`, and duplicate counters. Public APIs include `sctp_tsnmap_init`, `sctp_tsnmap_free`, `sctp_tsnmap_check`, `sctp_tsnmap_mark`, `sctp_tsnmap_skip`, `sctp_tsnmap_pending`, `sctp_tsnmap_renege`, and `sctp_tsnmap_num_gabs`.

## Control Flow
Initialization allocates or clears a bitmap and sets base/cumulative/max values around the initial TSN. `check` rejects old or untrackably large TSNs and detects duplicates. `mark` grows the bitmap if needed, fast-advances cumulative state for the exact next TSN when there are no gaps, or sets the corresponding bitmap bit and calls `sctp_tsnmap_update`. The update helper finds the first zero bit after the cumulative point and shifts the bitmap down as contiguous received TSNs advance. Gap-ack iteration scans set-bit ranges above cumulative TSN and emits SCTP gap blocks. `skip` advances cumulative/base state for PR-SCTP abandoned data, while `renege` clears a received bit when receive-buffer pressure forces data discard.

## Dependencies
The file uses Linux bitmap APIs, SCTP TSN comparison macros, SCTP gap-ack wire structs, and transport `sack_generation` updates.

## Integration Points
`ulpevent.c` marks TSNs when receive events are successfully allocated. SACK generation reads gap blocks and pending counts. `stream.c`, `stream_interleave.c`, and `ulpqueue.c` call skip/renege helpers during stream reset, FORWARD-TSN, and receive-buffer reneging.

## Risks
TSN arithmetic wraps, so all ordering depends on SCTP comparison macros rather than raw relational operators. Bitmap length is in bits but allocated as bytes through shifts; grow/copy sizes must remain consistent. Reneging after cumulative advancement is intentionally ignored and must not move the cumulative point backward.

## Test/Build Signals
Tests should cover in-order and out-of-order marking, duplicates, map growth, maximum window rejection, gap-ack generation boundaries, skip over partial maps, wraparound TSNs, and reneging behavior.
