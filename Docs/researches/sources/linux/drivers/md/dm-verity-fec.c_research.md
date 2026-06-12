# Research: sources/linux/drivers/md/dm-verity-fec.c

## Purpose
`dm-verity-fec.c` implements optional forward error correction for dm-verity. It uses Reed-Solomon parity blocks to recover corrupted data or hash blocks when normal verification fails, then revalidates the corrected block against the expected digest.

## Important APIs/Data Structures
- `verity_fec_decode()` is the exported recovery entry point used by dm-verity verification error paths.
- `__verity_fec_finish_io()` releases per-I/O FEC allocations after verification completes.
- `verity_is_fec_opt_arg()` and `verity_fec_parse_opt_args()` parse `use_fec_from_device`, `fec_blocks`, `fec_start`, and `fec_roots` table options.
- `verity_fec_ctr_alloc()`, `verity_fec_ctr()`, and `verity_fec_dtr()` allocate, validate, initialize, and tear down `struct dm_verity_fec`.
- Internal helpers `fec_read_bufs()`, `fec_decode_bufs()`, `fec_decode()`, and `fec_is_erasure()` manage deinterleaving, erasure detection, RS decode, and digest checks.
- Pools and caches allocate `struct dm_verity_fec_io`, Reed-Solomon control state, deinterleaving buffers, and corrected output buffers.

## Control Flow
During target construction, dm-verity allocates `v->fec`, parses FEC options, then `verity_fec_ctr()` validates matching data/hash block sizes, region sizing, device bounds, and roots. At verification time, `verity_fec_decode()` lazily allocates per-I/O FEC state, reads data/hash/parity shards for the target region through bufio clients, marks erasures, decodes with `decode_rs8`, copies corrected output to the requested destination, hashes it, and returns success only if it matches the expected digest. Finish and destructor paths release all mempool, bufio, device, and cache resources.

## Dependencies
This file depends on `dm-verity.h`, `dm-verity-fec.h`, device-mapper argument parsing and device references, `dm-bufio`, mempools, kmem caches, atomics, and Linux Reed-Solomon `rslib`/`decode_rs8` support selected by `CONFIG_DM_VERITY_FEC`.

## Integration Points
The main dm-verity target calls FEC setup from its constructor, calls `verity_fec_decode()` from hash mismatch/I/O error handling, calls `verity_fec_finish_io()` when a bio finishes, emits FEC status via `verity_fec_status_table()`, and calls `verity_fec_dtr()` from destructor. FEC shares the verity data device, hash device, digest routines, and block numbering.

## Risks
FEC assumes data and hash block sizes match and that `fec_blocks` covers data plus hash blocks; invalid layout can cause construction failure or unrecoverable blocks. Low-memory operation is complex because buffers are partially allocated from pools. Recursive recovery has a level field to limit nested correction. Correctness depends on rehashing recovered output; bypassing that check would be a security issue. Device-size and sector-shift overflow checks are important for untrusted table arguments.

## Test/Build Signals
Built into `dm-verity.o` only when `CONFIG_DM_VERITY_FEC=y`; Kconfig also selects Reed-Solomon libraries. Validation signals include dm-verity table construction with valid/invalid FEC options, corrupted data-block recovery, corrupted hash-block recovery, unrecoverable corruption, low-memory pool behavior, status corrected counters, and kernel builds with FEC disabled to ensure stubs in the header cover callers.
