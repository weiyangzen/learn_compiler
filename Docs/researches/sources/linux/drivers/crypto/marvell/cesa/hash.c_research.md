# Research: sources/linux/drivers/crypto/marvell/cesa/hash.c

## Purpose
Implements the Marvell CESA asynchronous hash and HMAC driver paths for MD5, SHA1, and SHA256. The file bridges Linux `ahash` requests onto either direct SRAM-driven execution or TDMA-backed execution, manages hash state across update/final boundaries, and registers the exported algorithm descriptors used by the rest of the CESA driver.

## Important APIs/Data Structures
- `struct mv_cesa_ahash_dma_iter` layers hash-specific DMA iteration on top of generic CESA DMA iterators.
- `struct mv_cesa_ahash_req` and nested `req.std` / `req.dma` state are the core per-request contexts consumed throughout the file.
- `mv_cesa_ahash_update()`, `mv_cesa_ahash_final()`, and `mv_cesa_ahash_finup()` are the primary request entry points.
- `mv_cesa_md5_init()`, `mv_cesa_sha1_init()`, `mv_cesa_sha256_init()` and the HMAC variants initialize algorithm-specific operation templates and digest state.
- `mv_md5_alg`, `mv_sha1_alg`, `mv_sha256_alg`, `mv_ahmac_md5_alg`, `mv_ahmac_sha1_alg`, and `mv_ahmac_sha256_alg` export the Linux crypto API registrations.

## Control Flow
- Requests start in the algorithm entry points, which update `creq->len`, mark `last_req` when appropriate, and route into `mv_cesa_ahash_queue_req()`.
- `mv_cesa_ahash_req_init()` decides whether the request can stay cached in software, use TDMA setup, or run via the standard SRAM path.
- The standard path uses `mv_cesa_ahash_std_step()` to copy state and payload into SRAM, adjust fragment flags, append padding when finalizing, and launch the engine.
- The DMA path builds a TDMA chain in `mv_cesa_ahash_dma_req_init()`, optionally adds cached bytes and padding buffers, and terminates with either a result DMA descriptor or a dummy completion wait.
- Completion handling flows through `mv_cesa_ahash_process()`, `mv_cesa_ahash_complete()`, and `mv_cesa_ahash_req_cleanup()`, which pull digest words back from hardware or DMA buffers and preserve leftover partial blocks for later updates.

## Dependencies
- Depends on `cesa.h` for engine structures, SRAM offsets, operation descriptor helpers, and queueing hooks.
- Uses Linux crypto core types from `<crypto/hmac.h>`, `<crypto/md5.h>`, `<crypto/sha1.h>`, and `<crypto/sha2.h>`.
- Uses DMA mapping and pool allocation APIs for cached blocks, padding buffers, and TDMA resources.

## Integration Points
- Registers algorithms consumed by the Linux kernel crypto API through the `struct ahash_alg` descriptors.
- Reuses generic CESA request scheduling via `mv_cesa_queue_req()` and generic DMA helpers from `tdma.c`.
- Shares engine load accounting through `engine->load`, influencing broader engine selection and balancing.

## Risks
- Correctness depends on careful fragment-mode transitions; mistakes in `FIRST/MID/LAST/NOT_FRAG` handling would corrupt incremental hashing.
- The file carries multiple format conversions for digest endianness, especially MD5 versus SHA families, which are easy regression points.
- The cache-and-replay logic for sub-block updates is subtle; failures can appear only on split update/final sequences.
- DMA and padding buffer cleanup paths are non-trivial and could leak or double-free if control flow changes.

## Test/Build Signals
- Build signal: this file contributes algorithm objects and relies on CESA capability flags such as TDMA availability.
- Runtime signals include successful registration of the exported hash/HMAC algorithms and correct behavior for `init/update/final`, `finup`, `digest`, `export`, and `import`.
- Good regression targets are split-request hashing, long messages that exceed single-fragment limits, HMAC setkey on oversized keys, and mixed DMA versus non-DMA execution.
