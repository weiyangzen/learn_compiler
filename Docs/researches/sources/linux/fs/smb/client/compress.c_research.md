# Research: sources/linux/fs/smb/client/compress.c

## Purpose

`compress.c` implements SMB 3.1.1 client-side compression support for outgoing write requests and request/response compression eligibility decisions. It samples uncompressed data to avoid wasting CPU and memory on data that is unlikely to compress, then uses the plain LZ77 encoder from `compress/lz77.c` to build an SMB2 compression transform message when compression is beneficial.

The file is compiled under `CONFIG_CIFS_COMPRESSION` through `compress.h`. It does not implement decompression itself in this source; its visible behavior is compression selection, LZ77 invocation, and construction of an `smb2_compression_hdr` wrapped request for the caller-supplied transport send function.

## Important APIs and Data Structures

- `bool should_compress(const struct cifs_tcon *tcon, const struct smb_rqst *rq)` decides whether an SMB2 read or write request should use negotiated compression. Writes must meet the minimum length and pass the compressibility heuristic; reads are eligible when negotiation/share flags allow compression.
- `int smb_compress(struct TCP_Server_Info *server, struct smb_rqst *rq, compress_send_fn send_fn)` copies write payload data out of `rq->rq_iter`, compresses it with LZ77, wraps the original SMB2 write header and compressed payload in a compression transform header, and calls `send_fn()`.
- `struct bucket` stores per-byte frequency counts for heuristic sampling.
- Heuristic helpers are `collect_sample()`, `is_compressible()`, `has_repeated_data()`, `is_mostly_ascii()`, `calc_byte_distribution()`, `has_low_entropy()`, and `cmp_bkt()`.
- Protocol constants and structures come from SMB2 headers: `SMB2_WRITE`, `SMB2_READ`, `struct smb2_write_req`, `struct smb2_hdr`, `struct smb2_compression_hdr`, `SMB2_COMPRESSION_TRANSFORM_ID`, `SMB3_COMPRESS_LZ77`, and `SMB2_COMPRESSION_FLAG_NONE`.

## Control Flow

`should_compress()` first validates that the tcon, session, and server exist, then requires server compression negotiation and `SMB2_SHAREFLAG_COMPRESS_DATA` on the share. For write commands, it checks the SMB2 write length against `SMB_COMPRESS_MIN_LEN` and calls `is_compressible()` on the request iterator. For read commands, it returns true once the negotiation and share checks pass, because the response is expected to be compressible by the server rather than by this client code.

`is_compressible()` samples input rather than scanning everything. It copies 2 KiB chunks with 2 KiB gaps at page-size intervals, with an effective maximum sample cap near 4 MiB, using a local copy of the `iov_iter` so the request iterator remains intact. It then applies quick tests first: repeated first-half/second-half data is accepted, mostly ASCII byte usage is accepted, and otherwise a 256-bucket frequency histogram is sorted descending for byte-distribution and entropy tests. If allocation or sample copying fails, it warns once and returns false.

`smb_compress()` is a write-compression send wrapper. It validates request shape, allocates a contiguous source buffer sized from `iov_iter_count()`, copies the iterator into that buffer without consuming the original iterator, allocates a worst-case LZ77 destination buffer using `lz77_compressed_alloc_size()`, and calls `lz77_compress()`. On success, it builds a three-vector request: compression transform header, original SMB2 write request header, and compressed payload. The header records the original payload size, LZ77 algorithm, no flags, and an offset equal to the original SMB request iov length. It then sends the compressed request through `send_fn(server, 1, &comp_rq)`.

If LZ77 returns `-EMSGSIZE` or the compressed size is not smaller than the source length, `smb_compress()` falls back to sending the original request. Other compression errors propagate after freeing temporary buffers.

## Dependencies

This file depends on kernel allocation and iterator APIs (`kvzalloc()`, `kvfree()`, `kzalloc_objs()`, `copy_from_iter()`, `copy_from_iter_full()`, `iov_iter_count()`, `iov_iter_advance()`), sorting (`sort()`), and math/log helpers (`ilog2()`, `umin()`). It includes CIFS/SMB2 client headers for session/share state, request structures, error helpers, and protocol constants.

Algorithmically it depends on `compress/lz77.h` for `lz77_compressed_alloc_size()` and `lz77_compress()`. It also depends on the request layout enforced by the caller: `smb_compress()` only accepts write requests whose first iov is exactly `sizeof(struct smb2_write_req)`.

## Integration Points

The exported `should_compress()` is intended to be called by SMB2/SMB3 send paths before dispatching read/write requests. It makes the policy decision based on negotiated server state (`server->compression.enabled`), share state (`tcon->share_flags`), command type, payload length, and local heuristic sampling.

The exported `smb_compress()` integrates with the transport through the `compress_send_fn` callback type. This lets the compression code remain independent of the exact SMB send routine while still preserving the expected CIFS send signature with `struct TCP_Server_Info`, credit count, and `struct smb_rqst`.

The transform request it builds is part of the SMB 3.1.1 compression protocol. It keeps the original SMB2 request header as a chained uncompressed segment and replaces only the write payload with LZ77-compressed bytes.

## Risks

The main correctness risk is iterator and length handling. `smb_compress()` assumes a write request with a single SMB2 write header iov and payload in `rq_iter`; malformed or unexpected request layouts return `-EINVAL`. Any future caller with a different iov arrangement must update this wrapper rather than relying on implicit compatibility.

The heuristic is intentionally conservative but may reject compressible data or accept marginal data. False positives cost CPU and allocation work before falling back to the original send if compression is ineffective. False negatives miss potential network savings. Entropy and distribution calculations rely on sorted bucket counts, not original byte values, so changes to the histogram flow should preserve that intended interpretation.

Memory pressure is possible because the implementation copies the full write payload into a contiguous temporary source buffer and allocates a worst-case destination buffer before compression. Very large writes are bounded by SMB request sizes elsewhere, but this path still has allocation-failure and latency implications.

The fallback branch checks `ret == -EMSGSIZE || dlen >= slen`; this depends on `lz77_compress()` updating `dlen` correctly even when compression is not beneficial. Any algorithm replacement must preserve that contract or adjust the fallback logic.

## Test and Build Signals

Build coverage requires `CONFIG_CIFS_COMPRESSION=y` or module-enabled equivalent. The file should compile with SMB2/SMB3 client structures and with `compress/lz77.c` linked in.

Useful runtime signals include the fallback behavior from LZ77 `-EMSGSIZE`, warnings from failed sample/source/destination allocations, and `smb_EIO(smb_eio_trace_compress_copy)` if iterator copying fails. Functional tests should verify that small writes below `SMB_COMPRESS_MIN_LEN` are not compressed, uncompressible writes are sent normally, compressible writes produce an SMB2 compression transform header with correct original size/offset/algorithm, reads are marked eligible only when negotiated/share flags allow it, and disabling share or server compression suppresses both read and write compression.
