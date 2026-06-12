# Research: sources/linux/fs/ubifs/scan.c

## Purpose
`scan.c` implements UBIFS logical eraseblock scanning. It reads an LEB into a caller-provided buffer, classifies nodes, padding, empty space, and corruption, and returns a structured list of scanned nodes. The scan is a common utility for journal replay, garbage collection, TNC in-the-gaps commit layout, and debugging.

## Important APIs and Data Structures
- `ubifs_scan_a_node()` classifies the bytes at a given LEB offset as a valid node, corrupt node, pad node/padding bytes, empty space, or garbage.
- `ubifs_start_scan()` allocates `struct ubifs_scan_leb`, reads the target LEB into `sbuf`, initializes its node list, and deliberately tolerates `-EBADMSG` because UBIFS node CRCs provide later validation.
- `ubifs_add_snod()` creates `struct ubifs_scan_node` entries with node type, offset, length, sequence number, and key when the scanned node is keyed.
- `ubifs_scan()` drives the full scan loop and returns either a populated `struct ubifs_scan_leb *` or an error pointer.
- `ubifs_end_scan()` records the aligned endpoint of valid content.
- `ubifs_scan_destroy()` frees the scan-node list and scan descriptor.
- `ubifs_scanned_corruption()` logs a bounded hex dump for diagnostics.

## Control Flow
`ubifs_scan()` first calls `ubifs_start_scan()` to allocate metadata and read the LEB. It then loops while at least eight bytes remain. Each iteration calls `ubifs_scan_a_node()`.

Positive returns from `ubifs_scan_a_node()` are padding lengths, so the scan skips forward. `SCANNED_EMPTY_SPACE` ends the node loop and triggers empty-space verification. `SCANNED_A_NODE` leads to `ubifs_add_snod()`, then the scan advances by the node length aligned to eight bytes. Garbage, bad pad nodes, and corrupt nodes go to the corruption path and return `-EUCLEAN`.

After the node loop, the endpoint must be min-I/O aligned. Remaining bytes are verified as all `0xff`, first in 32-bit chunks and then bytewise. Success returns the scan descriptor; errors destroy it before returning.

## Dependencies
The scanner depends on UBIFS node validation (`ubifs_check_node`), key parsing (`key_read`, `invalid_key_init`), LEB reads (`ubifs_leb_read`), debug/error logging, list primitives, allocation helpers, and UBIFS node constants such as `UBIFS_NODE_MAGIC`, `UBIFS_PAD_NODE`, `UBIFS_PADDING_BYTE`, and node size/alignment rules.

## Integration Points
`tnc_commit.c` uses `ubifs_scan()` in `layout_leb_in_gaps()` to identify obsolete index-node gaps that can be overwritten. Recovery and journal replay paths use scanning to rebuild in-memory state from media. Garbage collection uses the same representation to reason about nodes in an LEB. Debugging uses `ubifs_scanned_corruption()` output to expose on-media corruption.

## Risks
- The scanner intentionally ignores raw read `-EBADMSG` and relies on per-node CRC validation. If node validation is bypassed by callers, corrupted flash could be misinterpreted.
- Pad-node validation must maintain both length bounds and eight-byte alignment; otherwise subsequent nodes can be scanned at wrong offsets.
- `sbuf` must be `c->leb_size` bytes as required by the API. Callers providing smaller buffers will corrupt memory.
- The scan result stores node pointers into `sbuf`, so the buffer must outlive the `struct ubifs_scan_leb`.
- Corruption returns `-EUCLEAN`, which callers must distinguish from fatal I/O/allocation errors because it often means recovery is needed.

## Test and Build Signals
- Unit-style tests should exercise valid node sequences, raw padding bytes, pad nodes, empty LEBs, non-min-I/O-aligned empty starts, corrupt magic, corrupt node CRCs, and non-`0xff` empty space.
- Integration tests should verify journal replay, GC, and TNC in-gap commit paths handle `-EUCLEAN` correctly.
- Build signal is normal UBIFS compilation; this file has no config-specific branches.
