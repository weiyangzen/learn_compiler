# Research: sources/linux/net/sctp/inqueue.c

## Purpose

`inqueue.c` implements the SCTP inqueue abstraction. The inqueue accepts received SCTP packets, which can contain bundles or GSO fragment lists, and presents the state machine with one complete SCTP chunk at a time.

## Important APIs/Data Structures

- `struct sctp_inq` contains `in_chunk_list`, the current `in_progress` chunk wrapper, and a work item used as the immediate top-half callback.
- `sctp_inq_init()` initializes queue state and the callback work item.
- `sctp_inq_push()` appends a packet/chunk wrapper and directly invokes the configured handler.
- `sctp_inq_pop()` advances through the current packet, returns the next chunk, and initializes per-chunk fields such as `chunk_hdr`, `chunk_end`, `singleton`, `end_of_packet`, `pdiscard`, `auth`, and `has_asconf`.
- `sctp_inq_peek()` returns the next chunk header without advancing, when the current packet has more chunks.
- `sctp_inq_free()` releases queued and in-progress chunks.
- `sctp_inq_set_th_handler()` installs the callback that will drain the inqueue.

## Control Flow

Receive code calls `sctp_inq_push()` after associating an skb with an endpoint or association. If the receiver is dead, the chunk is dropped. Otherwise the chunk is queued, association input statistics are updated, and the configured callback is called immediately.

`sctp_inq_pop()` first finishes any active packet. If the previous chunk was singleton, end-of-packet, or marked for packet discard, it advances across GSO frag-list members or frees the packet wrapper when complete. If the packet still contains bundled chunks, it pulls skb data to the prior `chunk_end` and parses the next chunk header. When no packet is active, it dequeues the next packet and handles SCTP GSO layouts, including cover skbs and fragment lists.

After selecting an skb, the function sets the chunk header, computes the padded chunk end, pulls the fixed chunk header, and marks whether the chunk is singleton, end-of-packet, or malformed/truncated (`pdiscard`).

## Dependencies

The file depends on SCTP core structures and state-machine interfaces from `net/sctp/sctp.h` and `net/sctp/sm.h`, Linux list helpers, skb helpers, GSO metadata, and per-skb SCTP input control blocks.

## Integration Points

- `input.c` pushes receive chunks into the inqueue after packet validation and association lookup.
- The callback installed with `sctp_inq_set_th_handler()` is expected to call `sctp_inq_pop()` and feed chunks to SCTP state-machine processing.
- `sctp_inq_pop()` preserves GSO control-block fields so each fragment skb can still resolve its original head chunk, address family, and encapsulation port.

## Risks

The code is sensitive to skb data pointer movement and padded SCTP chunk lengths. Incorrect `chunk_end` calculation can cause parsing past the skb tail or cause valid bundled chunks to be discarded. GSO cover-skb handling must preserve the original control block and free the correct head skb. The immediate callback assumes callers already hold the right socket/BH context.

## Test/Build Signals

Build coverage comes from SCTP core compilation. Runtime signals include receive counters in `/proc/net/sctp/snmp`, plus state-machine behavior for bundled chunks, fragmented GSO skbs, and malformed chunk lengths. Useful tests include one-chunk packets, multi-chunk bundles, truncated chunks that set `pdiscard`, SCTP GSO packets with frag lists, and receiver-dead cleanup.
