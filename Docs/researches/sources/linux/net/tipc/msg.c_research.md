# Research: sources/linux/net/tipc/msg.c

## Purpose
`msg.c` implements allocation, initialization, validation, construction, fragmentation, bundling, reassembly, rerouting, cloning, and rejection helpers for TIPC message sk_buffs. It is the central C implementation behind the wire-format accessors in `msg.h`.

## Important APIs/data structures
- `one_page_mtu` computes a fallback MTU from page size, TIPC headroom, optional crypto overhead, and `skb_shared_info`.
- `tipc_buf_acquire()` allocates an fclone skb with TIPC/data-link headroom and sizes the data area.
- `tipc_msg_init()` and `tipc_msg_create()` initialize TIPC headers and common source/destination/error fields.
- `tipc_msg_validate()` verifies minimum pullability, header size, protocol version, declared size, max user payload, and skb length. It may replace the skb with a compact copy when `truesize` is too large relative to rounded data length.
- `tipc_msg_build()`, `tipc_msg_append()`, and `tipc_msg_fragment()` turn user iterators or existing skbs into packet queues, including fragment headers.
- `tipc_buf_append()`, `tipc_msg_assemble()`, and `tipc_msg_reassemble()` reassemble fragments into linear or frag-list backed messages.
- `tipc_msg_try_bundle()` and `tipc_msg_extract()` implement bundler outer messages and extraction of inner packets.
- `tipc_msg_reverse()` and `tipc_skb_reject()` build error returns.
- `tipc_msg_lookup_dest()` performs named-message reroute lookup through the name table.
- `__tipc_skb_queue_sorted()`, `tipc_msg_skb_clone()`, and `tipc_msg_pskb_copy()` support ordered queues and cloning/copying message chains.

## Control flow
Outgoing paths allocate with `tipc_buf_acquire()`, initialize with `tipc_msg_init()`, then either send one skb, append data to a queue, or build a fragment queue when payload size exceeds `pktmax`. Fragmentation wraps the original header/data behind `MSG_FRAGMENTER` headers and records fragment count/number. Bundling first verifies that the candidate is not a fragment, tunnel, or broadcast packet; it may expand the target skb, prepend a bundler header, and append aligned inner messages.

Incoming paths call `tipc_msg_validate()` before trusting header fields. Fragment receive calls `tipc_buf_append()` in sequence: the first fragment becomes the head, middle fragments coalesce or attach to `frag_list`, and the last fragment triggers validation of the reassembled skb. Bundled receive calls `tipc_msg_extract()` repeatedly, allocating a new skb for each inner message and validating it.

Error/retry flow is explicit: malformed or failed reassembly paths free the input and partial head; `tipc_msg_reverse()` consumes the original skb and returns a bounded data echo unless the message is droppable or already has an error code; named reroute increments a reroute counter and rewrites destination node/port only once.

## Dependencies
- Linux skb APIs: allocation, fclone, reserve/put/pull, coalescing, linearization, cloning, pskb copy, queue primitives.
- `msg.h` header bit accessors and skb control block layout.
- `addr.h` and `core.h` for TIPC address/scope helpers and constants.
- `name_table.h` for `tipc_nametbl_lookup_anycast()` during named destination lookup.
- `crypto.h` and `CONFIG_TIPC_CRYPTO` for headroom/tag sizing.
- Kernel iterator APIs through `struct msghdr` and `copy_from_iter*()`.

## Integration points
- Socket send paths use `tipc_msg_build()`/`tipc_msg_append()` to construct data packets.
- Link and node receive paths rely on `tipc_msg_validate()`, `tipc_buf_append()`, and queue helpers before dispatching packets.
- Node and socket error paths use `tipc_skb_reject()`/`tipc_msg_reverse()`.
- Named message forwarding integrates with the name table through `tipc_msg_lookup_dest()`.
- Broadcast, multicast, and local container paths use clone/reassemble helpers to deliver copies safely.

## Risks
- skb ownership is delicate: most error paths consume or null caller pointers, and double-free/use-after-free bugs are possible if callers ignore the documented ownership changes.
- `tipc_msg_validate()` can replace `*_skb`; callers must continue with the updated pointer.
- Fragment and bundle parsing depends on accurate message sizes and alignment. Any missing validation before header access would expose out-of-bounds reads.
- Large `truesize` mitigation changes buffer allocation under `GFP_ATOMIC`; failure rejects otherwise syntactically valid traffic.
- `tipc_msg_reverse()` copies at most `MAX_FORWARD_SIZE` bytes and suppresses some SYN+overload payloads; callers must not expect full payload echo.

## Test/build signals
- Build coverage comes from compiling TIPC with and without `CONFIG_TIPC_CRYPTO`.
- Runtime signals include fragment reassembly, bundle extraction, named reroute, skb clone/copy, and rejection paths under packet loss and malformed packet tests.
- Useful fault-injection points are skb allocation failure, `skb_linearize()` failure, partial `copy_from_iter`, duplicate sequence insertion, and invalid header sizes/version/declared lengths.
