# Research: sources/linux/drivers/crypto/ccp/ccp-crypto-sha.c

## Purpose
This file implements SHA and HMAC-SHA async hash algorithms on CCP hardware. It manages incremental hashing state, buffered partial blocks, HMAC ipad/opad derivation, state export/import, and registration for SHA1/224/256 on v3 hardware plus SHA384/512 on v5 hardware.

## Important APIs/Data Structures
- Completion and update flow: `ccp_sha_complete`, `ccp_do_sha_update`, `ccp_sha_update`, `ccp_sha_final`, `ccp_sha_finup`, `ccp_sha_digest`.
- State management: `ccp_sha_init`, `ccp_sha_export`, `ccp_sha_import`.
- HMAC support: `ccp_sha_setkey`, `ccp_hmac_sha_cra_init`, `ccp_hmac_sha_cra_exit`.
- Registration helpers: `struct ccp_sha_def`, `ccp_register_sha_alg`, `ccp_register_hmac_alg`, `ccp_register_sha_algs`.

## Control Flow
`ccp_sha_init` resets the request state and seeds the buffer with the HMAC ipad when a key is configured. `ccp_do_sha_update` buffers short inputs, otherwise builds a scatterlist spanning any buffered bytes and the new input, keeps a remainder block when needed because the hardware cannot finalize empty input, updates the total bit count, fills the SHA command with context SG, source SG, opad SG for HMAC finalization, and first/final flags, then enqueues it.

`ccp_sha_complete` captures any trailing remainder back into the request buffer and copies the final digest from `rctx->ctx` into `req->result` on final operations.

For HMAC, `ccp_sha_setkey` compresses oversized keys through a software shash transform, zero-pads to block size, derives ipad/opad by XOR, and stores opad in a scatterlist for hardware use. Registration creates both plain SHA and `hmac(shaX)` variants from common algorithm metadata.

## Dependencies
- Linux ahash, HMAC, shash, scatterwalk, and SHA constants.
- Shared CCP crypto definitions from `ccp-crypto.h`.

## Integration Points
- Registered through `ccp-crypto-main.c` into the hash algorithm list.
- Uses software `crypto_alloc_shash` children only for HMAC key preprocessing, while message hashing itself is offloaded.
- Submits generic SHA commands consumed by device-specific CCP back ends.

## Risks
- The buffered-update state machine is subtle, especially the “keep one block back” behavior for non-final aligned updates.
- HMAC correctness depends on software preprocessing and on the hardware command honoring `opad`/`msg_bits` semantics exactly.
- Per-update SG table allocation can fail and abort hash progression mid-stream.

## Test/Build Signals
- Build signals: registers multiple `ahash_alg` instances plus HMAC derivatives, gated by `ccp_version()`.
- Runtime signals: HMAC child-transform allocation failures during tfm init and `-EINVAL` on key-processing failures.
- Validation should cover streaming SHA, export/import recovery, HMAC with long keys, and version-dependent registration of SHA384/512.
