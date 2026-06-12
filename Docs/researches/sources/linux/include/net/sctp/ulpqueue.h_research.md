# Research: sources/linux/include/net/sctp/ulpqueue.h

## Purpose
This header declares the SCTP Upper Layer Protocol queue, which handles receive-side reassembly, ordering, partial delivery, reneging, and event propagation to sockets.

## Important APIs/data structures
- `struct sctp_ulpq` stores partial-delivery mode, the owning association, ordered reassembly queue, unordered reassembly queue, and lobby queue.
- APIs include initialization, flush/free, `sctp_ulpq_tail_data()`, `sctp_ulpq_tail_event()`, `sctp_ulpq_renege()`, partial delivery, abort partial delivery, clear partial delivery, SSN skip, TSN flush, and list reneging.

## Control flow
Accepted DATA chunks are tailed into the ULP queue. The queue reassembles fragments, orders data by stream sequencing rules, emits completed `sctp_ulpevent` skb lists, and enters partial-delivery mode when needed. FWDTSN or memory pressure can skip or renege queued chunks.

## Dependencies
The header references SCTP association, chunk, socket, sk_buff queues, allocation flags, and ULP events via the SCTP include graph.

## Integration points
It is embedded in `struct sctp_association` and is called by state-machine DATA/FWDTSN handling and stream-interleave callbacks. Its output feeds socket receive queues and event delivery.

## Risks
Reassembly and ordering must keep ordered and unordered paths separate. Partial-delivery mode must be cleared or aborted consistently to avoid stuck receives. Reneging can affect advertised receive windows and SACK state.

## Test/build signals
Runtime signals include fragmented ordered/unordered messages, partial delivery, memory-pressure reneging, FWDTSN skipping, receive queue flush, and socket close while data is queued.
