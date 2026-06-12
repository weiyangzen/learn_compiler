# Research: sources/linux/net/tipc/msg.h

## Purpose
`msg.h` defines the TIPC wire header layout, message user/type constants, skb control-block overlay, header bitfield accessors, fragment/bundle/link/group helper macros, and prototypes for message construction and parsing implemented in `msg.c`.

## Important APIs/data structures
- Header constants include `TIPC_VERSION`, payload message types, internal users, and canonical header sizes from `SHORT_H_SIZE` through `MAX_H_SIZE`.
- `struct tipc_skb_cb` overlays `skb->cb` with TIPC metadata for fragment tails, retransmission bookkeeping, multicast counters, validation flag, and optional crypto state.
- `struct tipc_msg` is a 15-word big-endian header container.
- `struct tipc_gap_ack` and `struct tipc_gap_ack_blks` represent gap ACK records used by link/broadcast loss reporting.
- `buf_msg()` casts skb data to a `tipc_msg`.
- `msg_word()`, `msg_set_word()`, `msg_bits()`, and `msg_set_bits()` are the primitive endian-aware field accessors.
- Inline helpers cover all major fields: version, user, header size, total size, data pointer, type, errors, reroute count, scope, ack/seqno, source/destination nodes and ports, name ranges, fragmentation metadata, link protocol metadata, bundler count, group fields, peer state, peer net hash, suggested address, and node ID payload.
- Queue helpers include `tipc_skb_peek()`, `tipc_skb_peek_port()`, `tipc_skb_dequeue()`, splice helpers, and `__tipc_skb_dequeue()`.

## Control flow
Most modules interact with TIPC packets by calling inline getters/setters in this header rather than directly decoding `hdr[]`. The first header words are shared between payload and internal messages, while later words are interpreted by message user/type. Several helpers intentionally alias the same bits for different protocols, for example link keepalive, droppable flags, Nagle ACKs, rcast, connection ACKs, group ACKs, and bundler count.

Queue helpers apply locking where appropriate for externally shared skb queues. Header helpers generally do not validate skb length or header size; callers are expected to run `tipc_msg_validate()` before parsing received traffic.

## Dependencies
- Linux TIPC public constants from `<linux/tipc.h>`.
- `core.h` for basic types, address constants, and helper macros such as sequence comparisons used by queue helpers.
- Linux skb and spinlock types indirectly through included core/kernel headers.
- `CONFIG_TIPC_CRYPTO` controls extra skb control-block fields and flags.

## Integration points
- `msg.c` implements the non-inline APIs declared here and depends on the inline bit accessors.
- Node, link, bearer, broadcast, socket, name distribution, and crypto code use these helpers as the shared message schema.
- Netlink and diagnostic paths use message-derived identifiers for link/node state reporting indirectly through node/link APIs.
- The skb queue helpers are used by socket receive, multicast, reassembly, and ordered delivery code.

## Risks
- Because fields are reused by protocol context, using a helper on the wrong message user/type can silently read or overwrite unrelated bits.
- The accessors assume the header is present and properly aligned in skb linear data; received traffic must be validated and pulled first.
- `struct tipc_skb_cb` must fit inside `skb->cb`; changes to fields or packing can break kernel assumptions.
- Endianness correctness depends on all writes going through `msg_set_word()`/`msg_set_bits()` or equivalent network-order logic.
- Header size constants and max size checks must stay synchronized with the actual word usage of all protocol variants.

## Test/build signals
- Compile-time coverage should include crypto and non-crypto builds to exercise both `tipc_skb_cb` layouts.
- Packet-format tests should verify encoded/decode round trips for payload, fragmenter, bundler, link protocol, name distributor, group protocol, and crypto messages.
- Sparse/lockdep/KASAN are useful because most functions are inline and can expose invalid skb access or queue locking mistakes at call sites.
