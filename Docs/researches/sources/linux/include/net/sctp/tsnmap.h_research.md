# Research: sources/linux/include/net/sctp/tsnmap.h

## Purpose
This header defines `struct sctp_tsnmap`, the SCTP receive-side tracking map for out-of-order Transmission Sequence Numbers and duplicate TSN reporting.

## Important APIs/data structures
- `struct sctp_tsnmap` stores the bit map pointer, base TSN, cumulative TSN ACK point, highest TSN seen, map length, pending data count, duplicate TSN count, and duplicate TSN array.
- `struct sctp_tsnmap_iter` stores iterator start state.
- APIs include initialization/free, check, mark, skip, renege, gap-block count, pending-data refresh, and accessors for cumulative TSN, max TSN, duplicates, and gap state.

## Control flow
On association setup, the TSN map is initialized from the peer initial TSN. Incoming DATA chunks are checked and marked; duplicates are recorded up to `SCTP_MAX_DUP_TSNS`. SACK generation queries cumulative TSN, gap blocks, and duplicate TSNs, with `sctp_tsnmap_get_dups()` resetting duplicate count after exposure. FWDTSN or reneging paths skip or clear entries.

## Dependencies
It includes SCTP constants and depends on SCTP gap ack block, transport, endian, and allocation types available through the larger SCTP include graph.

## Integration points
`struct sctp_association` embeds this map under `peer.tsn_map`. State-machine DATA/SACK/FWDTSN paths and ULP queue delivery use it to decide cumulative acknowledgement and out-of-order state.

## Risks
TSN arithmetic wraps, so implementation must use SCTP sequence comparison rules outside this header. The map length is bounded by SACK gap encoding constraints. This source declares `sctp_tsnmap_has_gap()` twice: first as a static inline definition and later as an external declaration with the same signature, which is a build/maintenance risk in this snapshot.

## Test/build signals
Runtime signals include in-order DATA, out-of-order DATA, duplicate TSNs, large TSN gaps, FWDTSN skip, reneging, and SACK gap block generation. Build should flag any conflict from the duplicate `sctp_tsnmap_has_gap()` declarations.
