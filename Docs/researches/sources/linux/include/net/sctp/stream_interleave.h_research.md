# Research: sources/linux/include/net/sctp/stream_interleave.h

## Purpose
This header defines the SCTP stream interleaving operation table used to abstract DATA versus I-DATA and FORWARD-TSN versus I-FORWARD-TSN behavior.

## Important APIs/data structures
- `struct sctp_stream_interleave` stores DATA and FTSN chunk lengths plus function pointers for data fragment creation, numbering, validation, ULP event generation, event enqueue, reneging, partial delivery start/abort, FTSN generation/validation/reporting/handling.
- `sctp_stream_interleave_init()` initializes a stream's interleave operations.

## Control flow
Association stream code calls through this table to create and parse data fragments. The selected implementation decides whether stream sequence numbers or message identifiers are used, how DATA reaches the ULP queue, and how skipped TSNs are reported and handled.

## Dependencies
The header uses SCTP association, chunk, sndrcvinfo, ULP queue/event, outqueue, and allocation types declared elsewhere in the SCTP headers.

## Integration points
It integrates with `struct sctp_stream` in `structs.h`, stream scheduling in `stream_sched.h`, ULP queue reassembly, outqueue FWDTSN generation, and ndata/interleaving capability negotiation.

## Risks
The function table must be initialized before helpers like `sctp_datachk_len()` dereference `stream->si`. DATA/I-DATA length and numbering mismatches can corrupt parsing, reassembly, or stream reset behavior. Partial-delivery callbacks must preserve ULP queue invariants.

## Test/build signals
Runtime signals include negotiated interleaving on/off, fragmented ordered and unordered messages, FWDTSN/I-FWDTSN behavior, partial delivery start/abort, and ULP receive ordering.
