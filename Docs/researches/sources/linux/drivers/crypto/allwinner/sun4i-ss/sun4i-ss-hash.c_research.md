# Research: sources/linux/drivers/crypto/allwinner/sun4i-ss/sun4i-ss-hash.c

## Purpose
Implements MD5 and SHA1 hashing for the sun4i Security System, including init/update/final/digest operations and state import/export.

## Important APIs/Data Structures
- TFM lifecycle: `sun4i_hash_crainit()`, `sun4i_hash_craexit()`
- Request lifecycle: `sun4i_hash_init()`, `sun4i_hash_update()`, `sun4i_hash_final()`, `sun4i_hash_finup()`, `sun4i_hash_digest()`
- State checkpointing: `sun4i_hash_export_md5()`, `sun4i_hash_import_md5()`, `sun4i_hash_export_sha1()`, `sun4i_hash_import_sha1()`
- Core worker `sun4i_hash()`
- `struct sun4i_req_ctx` fields such as buffered partial block data, hash words, byte counters, and mode flags

## Control Flow
TFM init resolves the parent algorithm template, stores the device pointer, resumes runtime PM, and sizes per-request context. Request init resets the request context and stores the hash mode. `sun4i_hash()` handles both update and final paths: it validates lengths, accumulates sub-block leftovers, streams full words into the engine, preserves intermediate digest state across updates, waits briefly after `SS_DATA_END`, then reads final digest words from MMIO registers with variant-specific SHA1 endianness handling. Wrapper functions set `SS_HASH_UPDATE` and/or `SS_HASH_FINAL` before calling the worker.

## Dependencies
Depends on `sun4i-ss.h`, ahash API types, scatterlist helpers, runtime PM, and algorithm registration from `sun4i-ss-core.c`.

## Integration Points
Registered through the ahash templates in `sun4i-ss-core.c`. Shares the device lock, PM lifecycle, and variant data from the common context.

## Risks
Incremental hashing is subtle because the engine cannot retain partial internal state between calls, so the driver manually snapshots hash state and buffers tail bytes. Endianness differences for SHA1 are variant-specific, and the small post-processing `ndelay(1)` is based on hardware behavior rather than a stronger completion signal.

## Test/Build Signals
Compiled whenever `CONFIG_CRYPTO_DEV_SUN4I_SS` is enabled. Good coverage includes one-shot and incremental hash sequences, import/export restore paths, zero-length finalization, and both supported variants' digest endianness.
