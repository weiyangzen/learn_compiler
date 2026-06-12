# Research: sources/linux/drivers/crypto/aspeed/aspeed-hace-hash.c

## Purpose
Implements the hash side of the Aspeed HACE accelerator. It exposes asynchronous SHA1/SHA2 algorithms, keeps per-request digest state for export/import, prepares either contiguous DMA buffers or AST2600 sg descriptor lists, and falls back to software hashing when the hardware path cannot continue.

## Important APIs/Data Structures
- SHA IV tables `sha1_iv`, `sha224_iv`, `sha256_iv`, `sha384_iv`, `sha512_iv`: seed request state for incremental hashing.
- `struct aspeed_sham_reqctx`: carries current digest image, byte counters, algorithm flags, command word, sg walk state, DMA addresses, and padding buffer.
- `struct aspeed_engine_hash`: in-flight request pointer, coherent source buffer, mapped digest/source DMA addresses, and callback hooks for `resume` and `dma_prepare`.
- `aspeed_sham_export()` / `aspeed_sham_import()`: serialize and restore digest state plus counters.
- `aspeed_ahash_fill_padding()`, `aspeed_ahash_update_counter()`: implement SHA-family length accounting and final block padding.
- `aspeed_ahash_dma_prepare()` and `aspeed_ahash_dma_prepare_sg()`: choose between contiguous-copy and sg-list submission depending on SoC generation.
- `aspeed_hace_ahash_trigger()`, `aspeed_ahash_complete()`, `aspeed_ahash_update_resume_sg()`: program registers, unmap resources, and either continue chunking or finalize the request.
- `aspeed_ahash_fallback()`: reconstructs software state with `export/import` and finishes the remaining data in software when the hardware path returns an immediate error.

## Control Flow
`aspeed_sham_init()` initializes the per-request command bits, block size, digest size, IV image, and counters based on the digest size of the selected ahash transform. `update`, `finup`, and `digest` store source sg metadata and enqueue the request on the HACE hash engine. Before each hardware round, `aspeed_ahash_prepare_request()` selects the correct DMA preparation strategy; AST2600 uses descriptor lists, older parts copy data into the coherent source buffer. Preparation computes how much aligned data can be processed, optionally appends padding on final blocks, maps the digest buffer, and records DMA addresses. `aspeed_hace_ahash_trigger()` writes source, digest/key buffer addresses, byte count, and command bits, then relies on the shared IRQ/tasklet path. On completion, the driver unmaps the digest buffer, optionally unmaps sg state, and either loops back through `aspeed_ahash_req_update()` for more blocks or copies the final digest into `req->result` and calls `crypto_finalize_hash_request()`. If the start path does not return `-EINPROGRESS`, `aspeed_ahash_do_request()` diverts the rest of the request to software with preserved intermediate state.

## Dependencies
- Shared device/register definitions from `aspeed-hace.h`.
- Linux ahash engine infrastructure plus `crypto/scatterwalk.h` helpers.
- SHA constant headers for IV initialization.
- DMA mapping helpers for both coherent buffer and scatter-gather descriptor flows.
- The HACE core probe/IRQ driver, which allocates `crypt_engine_hash`, coherent hash source memory, and the hash completion tasklet.

## Integration Points
- Registers `sha1`, `sha224`, `sha256`, and AST2600-only `sha384`/`sha512` as asynchronous ahash algorithms.
- Exposes `export`/`import` support so upper crypto layers can checkpoint partial state.
- Uses the common HACE interrupt/tasklet framework shared with the symmetric crypto engine.
- Falls back to the corresponding software ahash implementation via `HASH_FBREQ_ON_STACK` rather than failing the request outright.

## Risks
- Padding and chunk-size logic are subtle across 64-byte and 128-byte block families; mistakes would only appear on boundary-sized messages or finup transitions.
- The AST2600 sg path appends an extra DMA-mapped padding buffer into the descriptor list; teardown mismatches can leak mappings or leave stale DMA state.
- `crypto_finalize_hash_request()` receives `rctx->total - rctx->offset` as the error/status argument in the success path, so any future refactor must preserve the current expectation that zero means success.
- The fallback path depends on export/import fidelity; if request state layout changes, software continuation could silently diverge from hardware state.

## Test/Build Signals
- Build signals come from successful linkage against ahash engine and scatterwalk APIs.
- Runtime signals include registration of the Aspeed SHA algorithms and correct digest output for streaming `update`/`finup`/`digest` workloads, especially across export/import and AST2600 SHA384/SHA512 support.
- Failure signals include DMA mapping warnings, unsupported digest-size warnings, or fallback activation when a hardware round cannot start.
