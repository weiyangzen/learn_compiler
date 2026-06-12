# Research: sources/linux/net/6lowpan/nhc.c

## Purpose
This file implements the registry and dispatch path for 6LoWPAN Next Header Compression (NHC). It maps IPv6 `nexthdr` values and compressed NHC IDs to registered handlers, then invokes their compression or uncompression callbacks.

## Important APIs/data structures
- `lowpan_nexthdr_nhcs[]` is the global table indexed by IPv6 next-header number.
- `lowpan_nhc_lock` serializes registration, deletion, and callback lookup.
- `lowpan_nhc_check_compression()` reports whether a header has a registered compressor.
- `lowpan_nhc_do_compression()` calls the selected `compress` callback and removes the uncompressed transport/header bytes from the skb.
- `lowpan_nhc_do_uncompression()` locates an NHC by encoded ID, calls `uncompress`, sets `ipv6hdr.nexthdr`, and resets transport header state.
- `lowpan_nhc_add()` and `lowpan_nhc_del()` are exported registration APIs.

## Control flow
Compression first checks `hdr->nexthdr` under the spinlock. The real compression pass repeats the lookup to handle module changes between the check and emit phases, fixes raw-socket transport header positioning if needed, calls the registered callback, and pulls the original next-header length from the skb. Uncompression fetches the first compressed byte, scans registered handlers for `(id & idmask) == id`, invokes its uncompress callback with required headroom, installs the restored IPv6 next-header value, and dumps the restored transport header for debug.

## Dependencies
The code depends on Linux skb helpers, `NEXTHDR_MAX`, IPv6 header definitions, and the `struct lowpan_nhc` contract from `nhc.h`. It expects callback implementations to use 6LoWPAN helpers such as `lowpan_fetch_skb()` and `lowpan_push_hc_data()`.

## Integration points
Small NHC modules register descriptors through `module_lowpan_nhc()`. The 6LoWPAN IPHC path calls the check/compress/uncompress APIs while constructing or parsing compressed packets. Module unload calls `lowpan_nhc_del()`, which clears the table and waits with `synchronize_net()`.

## Risks
Callbacks execute while `lowpan_nhc_lock` is held with bottom halves disabled, so callback work must stay bounded and avoid sleeping. The file acknowledges a race where a module may disappear between compression check and compression; it drops the packet if the handler is gone. Only one handler per IPv6 next-header value can be registered, so RFC6282 and RFC7400 variants for the same protocol compete depending on configured modules.

## Test/build signals
Build success depends on `nhc.h` descriptors and 6LoWPAN core symbols. Runtime validation should include UDP compression, unsupported NHC IDs returning warnings, module load/unload of NHC handlers, and malformed skbs that fail `pskb_may_pull()`.
