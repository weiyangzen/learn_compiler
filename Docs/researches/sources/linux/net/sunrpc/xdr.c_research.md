# Research: sources/linux/net/sunrpc/xdr.c

## Purpose
`xdr.c` is the generic XDR buffer and stream implementation for SunRPC. It provides primitive encoders, stream encode/decode cursors, `xdr_buf` page/head/tail manipulation, subsegment extraction, byte/word read-write helpers, array processing, and opaque authentication helpers.

## Important APIs/data structures
- Primitive encoders: `xdr_encode_netobj()`, `xdr_encode_opaque_fixed()`, `xdr_encode_opaque()`, `xdr_encode_string()`, and `xdr_terminate_string()`.
- Buffer helpers: `xdr_inline_pages()`, `xdr_buf_to_bvec()`, `xdr_alloc_bvec()`, `xdr_free_bvec()`, `xdr_buf_from_iov()`, `xdr_buf_subsegment()`, and `xdr_buf_trim()`.
- Stream positioning and setup: `xdr_stream_pos()`, `xdr_page_pos()`, `xdr_init_encode()`, `xdr_init_encode_pages()`, `xdr_init_decode()`, `xdr_init_decode_pages()`, and `xdr_finish_decode()`.
- Stream mutation: `xdr_reserve_space()`, `xdr_reserve_space_vec()`, `xdr_truncate_encode()`, `xdr_truncate_decode()`, `xdr_restrict_buflen()`, `xdr_write_pages()`, `xdr_read_pages()`, `xdr_set_pagelen()`, and `xdr_enter_page()`.
- Generic access helpers: `read_bytes_from_xdr_buf()`, `write_bytes_to_xdr_buf()`, `xdr_decode_word()`, `xdr_encode_word()`, `xdr_decode_array2()`, `xdr_encode_array2()`, and `xdr_process_buf()`.
- Higher-level stream helpers: `xdr_stream_subsegment()`, `xdr_stream_move_subsegment()`, `xdr_stream_zero()`, `xdr_stream_decode_string_dup()`, `xdr_stream_decode_opaque_auth()`, and `xdr_stream_encode_opaque_auth()`.
- Core data structures are `struct xdr_buf`, `struct xdr_stream`, `struct kvec`, arrays of `struct page *`, and optional `struct bio_vec`.

## Control flow
- Encoding begins with `xdr_init_encode()` or `xdr_init_encode_pages()`, then callers reserve space with `xdr_reserve_space()` or vector variants. The stream commits buffered cursor changes with `__xdr_commit_encode()`, expands tail/page space when possible, and updates `xdr_buf` length.
- Decoding begins with `xdr_init_decode()` or page-specific setup. `xdr_inline_decode()` returns contiguous data when possible or uses scratch space when an XDR item spans head/pages/tail.
- Page movement helpers shift data left or right across head, page list, and tail to support page-aligned large payload handling in `xdr_read_pages()`, `xdr_set_pagelen()`, `xdr_enter_page()`, and subsegment movement.
- Byte and word helpers derive a bounded `xdr_buf` subsegment, then copy through head, pages, and tail in order.
- Array encoding/decoding reads or writes the XDR element count, validates bounds, then invokes a caller-provided element codec across possibly split elements.
- Opaque auth helpers encode or decode RFC5531 flavor/body fields while enforcing `RPC_MAX_AUTH_SIZE`.

## Dependencies
- Kernel memory and page APIs: `kmap_atomic()`, `kmap()`, `flush_dcache_page()`, page arrays, and allocation helpers.
- `linux/sunrpc/xdr.h` supplies the public data structures, macros, and inline helpers such as `XDR_QUADLEN`.
- `linux/sunrpc/msg_prot.h` supplies RPC authentication size constants.
- `bio_vec` support is used by socket and RDMA send paths to map `xdr_buf` content into scatter/gather IO.
- SunRPC tracepoints record send buffer details in transport paths.

## Integration points
- Server sockets use `xdr_buf_to_bvec()` to send UDP and TCP replies.
- RPC client transports prepare, transmit, and receive request buffers as `xdr_buf` instances.
- RPC/RDMA code uses the head/page/tail layout and stream helpers to marshal chunk lists, inline payloads, and backchannel messages.
- Authentication, NFS, NFSD, and lock-manager code depend on the primitive and stream XDR helpers for protocol encoding/decoding.

## Risks
- The source snapshot contains apparent duplicated or malformed lines in several movement helpers and subsegment setup, such as duplicate assignments and extra pointer increments. These are high-risk build or data-corruption signals.
- Head/page/tail shifting is subtle: off-by-one errors can corrupt XDR payloads or write beyond supplied page vectors.
- Sparse-page fill allocates pages lazily; allocation failure truncates available length and must be handled by callers.
- `xdr_buf_to_bvec()` warns and truncates on `bio_vec` overflow; callers must size arrays for worst-case head, pages, and tail.
- `xdr_xcode_array2()` maps pages while processing split elements; every error path must unmap any mapped page and free temporary element storage.
- Stream scratch handling must preserve XDR four-byte alignment and bounds checks, otherwise protocol decoders can accept malformed data.

## Test/build signals
- Build should cover all exported symbols and configurations with highmem/page mapping support.
- Unit coverage should include primitive opaque encoding with padding, stream reserve across head/page/tail boundaries, truncation, subsegments spanning all three regions, zeroing, moving left/right, and array elements split across page boundaries.
- Integration signals include successful RPC client/server encode/decode, correct `xdr_buf_to_bvec()` counts for UDP/TCP replies, and no warnings from overflow or misaligned-data checks.
