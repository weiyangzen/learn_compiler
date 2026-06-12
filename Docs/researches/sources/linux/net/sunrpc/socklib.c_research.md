# Research: sources/linux/net/sunrpc/socklib.c

## Purpose
`socklib.c` provides common socket helpers shared by SunRPC client and server transports. It copies and checksums skb payloads into XDR buffers and sends segmented XDR buffers directly to sockets.

## Important APIs/Data Structures
- `struct xdr_skb_reader` tracks the source `sk_buff`, current offset, remaining byte count, checksum state, and accumulated checksum.
- `csum_partial_copy_to_xdr` copies skb data into an `xdr_buf` while validating checksum when needed.
- `xprt_sock_sendmsg` sends an `xdr_buf` head, page data, and tail using socket iterators, optionally prepending an RPC record marker.
- Internal helpers include `xdr_skb_read_bits`, `xdr_partial_copy_from_skb`, `xprt_send_kvec`, `xprt_send_pagedata`, and `xprt_send_rm_and_kvec`.

## Control Flow
Receive-side copying starts in `csum_partial_copy_to_xdr`. If the skb checksum is already unnecessary, it copies data into the XDR head, pages, and tail and verifies no bytes remain. Otherwise it computes or extends the checksum as each chunk is copied, then folds the final checksum and reports failure on mismatch.

`xdr_partial_copy_from_skb` copies in XDR layout order. Sparse XDR pages can be allocated on demand with `GFP_NOWAIT`, and mapped pages are flushed after writing. Short copies stop the transfer and report copied bytes or `-ENOMEM` if no progress was made.

Send-side flow in `xprt_sock_sendmsg` computes the remaining bytes from the base offset plus optional record marker. It sends head data first, then page data, then tail data, using `MSG_MORE` until the final segment. Positive partial sends are accumulated in `sent_p`; transport errors are returned.

## Dependencies
The file depends on skb copy/checksum helpers, page mapping, XDR buffer layout, socket `sock_sendmsg`, iov/bvec iterators, RPC record markers, and kernel network device checksum reporting.

## Integration Points
- Socket-based RPC client transports call `xprt_sock_sendmsg` to transmit requests.
- Socket-based RPC server or client receive paths can call `csum_partial_copy_to_xdr` to populate XDR receive buffers from skbs.
- `socklib.h` declares the public helpers for transport code.

## Risks
- `csum_partial_copy_to_xdr` initializes `desc.count` from `desc.offset`, relying on the zero-initialized field in the compound initializer; future edits could accidentally change that assumption.
- Sparse page allocation can return a successful short copy, so callers must distinguish partial progress from complete receive.
- Page copy uses `kmap_atomic` and `flush_dcache_page`; missing flush or bad page pointers would corrupt data on cache-sensitive architectures.
- `xprt_sock_sendmsg` must correctly handle base offsets across marker, head, pages, and tail, especially after partial sends.
- `MSG_MORE` management affects stream behavior and packetization.

## Test/Build Signals
- Build signals include correct use of iterator APIs and availability of XDR/skb checksum helpers.
- Runtime signals include successful UDP checksum validation, zero-copy-like page sends through bvec iterators, correct short-send accounting in `sent_p`, and `-ENOTSOCK` when no socket is supplied.
- Edge tests should cover sparse pages, checksum failure, base offsets in the middle of each XDR segment, and sends with and without record markers.
