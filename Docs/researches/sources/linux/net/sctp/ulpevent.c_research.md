# Research: sources/linux/net/sctp/ulpevent.c

## Purpose
`ulpevent.c` builds, owns, reads, and frees SCTP upper-layer protocol events. These events wrap received DATA or SCTP socket notifications in skbs delivered to userspace via socket receive queues.

## Important APIs/Data Structures
The central structure is `struct sctp_ulpevent`, stored in skb control storage. Important constructors include association change, peer address change, remote error, send failed, shutdown, adaptation, receive message, partial delivery, auth key, sender dry, stream reset, association reset, and stream change events. Reader helpers populate ancillary data for `SCTP_SNDRCV`, `SCTP_RCVINFO`, and `SCTP_NXTINFO`. Lifetime APIs are `sctp_ulpevent_free` and `sctp_queue_purge_ulpevents`.

## Control Flow
Notification constructors allocate or clone skbs, prepend the notification structure, fill RFC-defined fields, and attach the owning association. Receive-message construction first checks receive-buffer accounting, clones the chunk skb, marks the TSN in the peer TSN map, trims padding, stores chunk ownership, updates receive-window accounting, and copies stream/TSN/flag metadata into the event. Freeing notifications releases the association owner; freeing data recursively releases fragment accounting, restores rwnd, drops chunk references, and frees the skb.

## Dependencies
It depends on SCTP chunk layout, TSN map marking, association refcount/rwnd helpers, socket receive-buffer accounting, skb clone/copy APIs, SCTP UAPI notification structs, and protocol-family address conversion for peer address notifications.

## Integration Points
`ulpqueue.c` and `stream_interleave.c` create receive-message events and enqueue notifications. State-machine code creates association and transport notifications. `stream.c` creates stream reset/change notifications. Socket recvmsg paths call the ancillary-data readers.

## Risks
The receive path marks TSNs only after skb allocation succeeds; moving this ordering can acknowledge data that cannot be delivered. Recursive skb fragment release must match recursive receive accounting. Notification payload lengths must match UAPI structures, especially cloned ERROR/ABORT/SEND_FAILED payloads with padding removed.

## Test/Build Signals
Tests should cover all notification constructors, receive-buffer exhaustion, TSN map marking failure, ancillary cmsg output, partial-delivery events, recursive fragmented skb release, and queue purge accounting.
