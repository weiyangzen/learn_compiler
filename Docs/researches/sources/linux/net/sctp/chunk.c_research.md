# Research: sources/linux/net/sctp/chunk.c

## Purpose
`chunk.c` implements SCTP data-message fragmentation and outbound DATA chunk grouping. It creates refcounted `sctp_datamsg` containers, fragments user data into SCTP chunks according to PMTU and protocol constraints, tracks partial-reliability abandonment, and records send failure state.

## Important APIs/Data Structures
`struct sctp_datamsg` is initialized by `sctp_datamsg_init()` with refcount, failure fields, delay/abandonment state, expiration, and a fragment list. Chunks reference the datamsg through `chunk->msg`, and the datamsg references chunks through `frag_list`.

Primary functions are `sctp_datamsg_from_user()`, `sctp_datamsg_free()`, `sctp_datamsg_put()`, `sctp_chunk_abandoned()`, and `sctp_chunk_fail()`. Internal helpers allocate, destroy, hold, and assign datamsg references.

## Control Flow
`sctp_datamsg_from_user()` allocates a datamsg, computes optional PR-SCTP TTL expiration, determines max DATA payload from the association fragmentation point, and accounts for AUTH, SACK bundling, and Cookie-ECHO bundling overhead. It then loops over the user iterator, creates first/middle/last DATA fragments through the stream scheduler's `make_datafrag()`, copies user bytes into each chunk, assigns the selected shared key if DATA auth is requested, normalizes the skb data pointer, and links the chunk into the datamsg.

On error, all created chunks are freed and the datamsg reference is dropped. Datamsg destruction walks fragments, optionally emits send-failed ULP events for failed sends, drops chunk references, decrements debug object counts, and frees the datamsg. `sctp_chunk_abandoned()` evaluates PR-SCTP TTL and retransmission policies and updates association and stream abandonment counters. `sctp_chunk_fail()` marks the whole datamsg as failed with an error code.

## Dependencies
The file depends on SCTP association, stream scheduling, chunk creation, AUTH helpers, ULP event creation, PR-SCTP policy macros, skb helpers, iov iterators, timers/jiffies, and object-count debugging. It includes `<net/sctp/sctp.h>` and `<net/sctp/sm.h>`.

## Integration Points
Sendmsg paths use `sctp_datamsg_from_user()` to convert application data into outbound chunks. Outqueue and stream schedulers consume the fragment list. AUTH integration adjusts payload space and sets per-chunk shared keys. ULP queues receive send-failed events during datamsg destruction. Partial reliability interacts with retransmission and abandonment logic through `sctp_chunk_abandoned()`.

## Risks
Fragment-size calculation must account for AUTH/SACK/Cookie-ECHO overhead without underflowing `max_data`. A zero association frag point is handled with a warning and fallback, but it signals upstream PMTU/fragment setup problems. User iterator copy failures require complete cleanup. Refcounting is subtle because datamsg and chunks hold each other until final destruction. PR-SCTP abandonment is policy-specific, and only some policies are handled in this file.

## Test/Build Signals
Build signals are SCTP core compilation. Runtime tests should cover unfragmented and fragmented sends, AUTH-enabled DATA sends, pending SACK and Cookie-ECHO bundling adjustments, copy-from-user errors, send failure notifications, TTL and retransmission PR-SCTP abandonment counters, and object-count cleanup for datamsg/chunks.
