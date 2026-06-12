# Research: sources/linux/net/9p/protocol.c

## Purpose
This file implements 9P protocol message sizing, encoding, decoding, and helpers for stat and directory-entry parsing.

## Important APIs/data structures
- `p9_msg_buf_size()` estimates request or response buffer sizes from message type and format string.
- `p9pdu_vwritef()` encodes typed fields into a `struct p9_fcall`.
- `p9pdu_readf()` decodes typed fields from a `struct p9_fcall`.
- `p9pdu_prepare()`, `p9pdu_finalize()`, and `p9pdu_reset()` manage common PDU header state.
- `p9stat_read()` and `p9dirent_read()` decode standalone stat and directory-entry buffers.
- `p9stat_free()` releases strings allocated during stat decoding.

## Control flow
The client creates an fcall, writes a placeholder header with `p9pdu_prepare()`, encodes fields according to a compact format language, and finalizes by rewriting the size at the start. Decoding walks the same format language, reading little-endian integers, counted strings, qids, stats, data blobs, arrays, and 9P2000.L stat structures. The optional `?` marker stops parsing fields that only exist in 9P2000.u/L when the protocol is legacy. Message sizing uses request type and format arguments to avoid overallocating for common small messages while still reserving enough room for variable-size replies and error replies.

## Dependencies
The implementation depends on `net/9p/9p.h`, `net/9p/client.h`, endian helpers, allocation APIs, iov_iter copy helpers, tracepoints, and the local `protocol.h` declarations.

## Integration points
`client.c` uses these helpers for every 9P request and response. V9FS directory and stat paths use exported `p9stat_read()` and `p9dirent_read()` for parsing server-provided buffers.

## Risks
The format language is compact and unchecked beyond `BUG()` for unexpected specifiers; callers must pass the exact argument types. Buffer sizing relies on matching message type and format string. Decoding strings allocates memory that callers must free. Data blob decoding returns pointers into the PDU buffer, so lifetime is tied to the request.

## Test/build signals
Unit-style tests should round-trip each format specifier, validate legacy vs 9P2000.u/L optional fields, exercise oversized strings and buffers, parse stat/dirent records, and fuzz malformed PDUs for `-EFAULT` or `-ENOMEM` behavior rather than overread.
