# Research: sources/linux/drivers/crypto/caam/caamhash.c

## Purpose
`caamhash.c` implements the non-DPAA2 CAAM ahash driver that runs over CAAM job rings and the crypto engine. It provides SHA/MD5 HMAC and digest algorithms, plus AES-XCBC/CMAC keyed hash variants, by constructing shared descriptors and per-request job descriptors for the CAAM MDHA/class1 engines.

## Important APIs/Data Structures
- `struct caam_hash_ctx`: per-transform state holding four shared descriptors (`update`, `update_first`, `fin`, `digest`), key storage, DMA addresses, DMA directions, selected job ring device, context length, and algorithm metadata.
- `struct caam_hash_state`: per-request state with buffered tail bytes, saved CAAM context, current DMA mappings, current edesc, and function pointers implementing the hash-state machine.
- `struct caam_export_state`: serialized subset of request state used by `ahash_export()` and `ahash_import()`.
- `struct ahash_edesc`: request-local descriptor package combining job descriptor, optional SEC4 SG table, DMA bookkeeping, and backlog flag.
- `ahash_set_sh_desc()`, `axcbc_set_sh_desc()`, `acmac_set_sh_desc()`: build the transform’s reusable shared descriptors.
- `ahash_enqueue_req()` and `ahash_do_one_req()`: bridge normal or backlog requests into direct job-ring enqueue or crypto-engine mediated submission.
- Registration lifecycle: `caam_algapi_hash_init()`, `caam_algapi_hash_exit()`, `caam_hash_alloc()`, `caam_hash_cra_init()`, `caam_hash_cra_exit()`.

## Control Flow
- Driver init `caam_algapi_hash_init()` inspects CAAM hardware registers to determine MDHA presence and digest-size limits, then registers keyed and unkeyed algorithms from `driver_hash[]` through `crypto_engine_register_ahash()`.
- Transform init `caam_hash_cra_init()` allocates a job ring, chooses class1 vs class2 hashing mode and DMA directions based on algorithm type and SEC era, maps key/descriptor storage, sets request size, and builds descriptors immediately for unkeyed algorithms.
- `ahash_setkey()` handles HMAC keys, digesting oversized keys first through `hash_digest_key()`, setting split-key metadata, and rebuilding shared descriptors. AES-XCBC/CMAC use dedicated setkey and descriptor constructors.
- Request processing is state-machine based:
  - `ahash_init()` seeds first-update behavior.
  - `ahash_update_first()` either buffers insufficient data or submits the first hardware update job.
  - later `ahash_update_ctx()` and `ahash_update_no_ctx()` manage saved context and block buffering.
  - `ahash_final_*`, `ahash_finup_*`, and `ahash_digest()` choose descriptor templates and output handling depending on whether CAAM context already exists.
- Completion handlers (`ahash_done`, `ahash_done_bi`, `ahash_done_ctx_src`, `ahash_done_ctx_dst`) decode status, unmap DMA, copy result bytes or preserve trailing data/context, free edescs, and signal the crypto API or engine.

## Dependencies
- Local CAAM support code: `compat.h`, `regs.h`, `intern.h`, `desc_constr.h`, `jr.h`, `error.h`, `sg_sw_sec4.h`, `key_gen.h`, `caamhash_desc.h`.
- Linux crypto engine and hash internals: `<crypto/internal/engine.h>`, `<crypto/internal/hash.h>`.
- DMA/scatterlist infrastructure for SG tables, per-request buffers, and imported/exported state.
- Hardware register access through `caam_drv_private` and job-ring abstractions.

## Integration Points
- Registers `/proc/crypto` algorithms such as `sha1-caam`, `hmac-sha256-caam`, `xcbc-aes-caam`, and `cmac-aes-caam`.
- Uses exported descriptor builders from `caamhash_desc.c` for standard hash shared descriptors.
- Integrates tightly with the CAAM job-ring driver: each tfm gets a JR from `caam_jr_alloc()`, requests are submitted with `caam_jr_enqueue()`, and backlog traffic may be mediated by `crypto_engine`.
- Consumes hardware capability data directly from CAAM performance/version registers rather than an MC object.

## Risks
- The request state machine is subtle, especially around buffered partial blocks and the XCBC/CMAC rule to retain the final full block until finalize.
- DMA direction choices depend on SEC era and algorithm family; mistakes would lead to stale descriptors or corrupted context.
- `hash_digest_key()` performs an internal synchronous hash request to compress oversized HMAC keys, so failures there affect setkey time rather than request time and can be harder to trace.
- Backlog handling splits completion responsibility between direct CAAM completion and crypto-engine finalization, which is easy to regress when touching enqueue logic.

## Test/Build Signals
- Build signal is module-style registration through `caam_algapi_hash_init()`/`exit()` from the broader CAAM core.
- Runtime success is indicated by hash algorithms appearing in `/proc/crypto` and requests completing via direct JR enqueue or crypto-engine retry paths.
- High-value coverage includes keyed and unkeyed hashes, XCBC/CMAC edge cases, export/import round trips, oversized HMAC keys, backlog submission, and hardware configurations that only support LP256-sized digests.
