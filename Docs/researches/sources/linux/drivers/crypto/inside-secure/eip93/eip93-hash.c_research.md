# Research: sources/linux/drivers/crypto/inside-secure/eip93/eip93-hash.c

## Purpose
- Implements standalone hash and HMAC algorithms for the EIP93 engine, covering MD5, SHA1, SHA224, and SHA256.
- Adapts the hardware's block-oriented hash engine and SA/state model to Linux `ahash` operations, including incremental update, export/import, zero-message handling, and HMAC special cases.

## Important APIs/Data Structures
- `struct eip93_hash_reqctx` from `eip93-hash.h` is the core request state: embedded SA records and SA state, DMA addresses, staging buffer, queued 64-byte blocks, partial/final flags, and accumulated length.
- `eip93_hash_handle_result()` is the completion callback that unmaps the hash state, byte-swaps non-MD5 digests, copies final/intermediate results out of `sa_state`, frees DMA resources, and completes the `ahash_request`.
- `__eip93_hash_init()` programs the SA record for hash-only mode and duplicates the SA when HMAC needs separate non-final and final behavior.
- `__eip93_hash_update()` accumulates data into 64-byte blocks, queues full blocks in a linked list, and optionally submits them as non-final hardware requests.
- `__eip93_hash_final()` handles zero-length-message software fallbacks, marks the request as final, maps DMA when needed, and submits the last block with optional HMAC finalization.
- The file exports eight `struct eip93_alg_template` objects for plain hash and HMAC variants.

## Control Flow
- `eip93_hash_init()` seeds `sa_state` with the selected algorithm's initial digest constants, resets request bookkeeping via `__eip93_hash_init()`, and preloads `ipad` into the cache buffer for HMAC transforms.
- `update` DMA-maps the live SA record and state, then `__eip93_hash_update()` copies request data into a cached block buffer, spools complete 64-byte blocks onto a list, and submits them in reverse list order so the oldest block is processed first.
- `finup` optionally maps state/SA, calls `__eip93_hash_update()` without forcing immediate completion of queued blocks, then sends the final cached block through `__eip93_hash_final()`.
- Finalization for non-HMAC zero-length requests bypasses hardware entirely and copies precomputed zero-message digests into `req->result`.
- HMAC handling is split: normal intermediate blocks use a modified SA with `CMD_HMAC` cleared, while the last block swaps to `sa_record_hmac` so hardware applies the outer digest only once.

## Dependencies
- Uses Crypto API ahash interfaces, standard digest constants from `<crypto/md5.h>`, `<crypto/sha1.h>`, and `<crypto/sha2.h>`, DMA APIs, and delay helpers.
- Depends on `eip93-common.c` for SA formatting and the common HMAC key-preparation helper.
- Relies on the EIP93 driver core in `eip93-main.c` to dispatch `EIP93_DESC_HASH` completions back into `eip93_hash_handle_result()`.

## Integration Points
- Registered by `eip93-main.c` when the hardware advertises the corresponding MD5/SHA option bits.
- Reused indirectly by AEAD/HMAC setup in `eip93-common.c`, which allocates `sha*-eip93` or `md5-eip93` transforms to precompute ipad/opad digests.
- Export/import support makes this file part of Linux incremental-hash state migration paths, not just one-shot digest operations.

## Risks
- The request path maps SA state and SA record around each update/final sequence; cleanup correctness depends on every early-exit path unmapping both pieces exactly once.
- `__eip93_hash_update()` builds a linked list of full blocks and then iterates it in reverse order; that preserves input order, but the coupling between list insertion policy and reverse traversal is subtle.
- HMAC behavior depends on the duplicate-SA workaround for hardware that finalizes the inner hash too aggressively when `CMD_HMAC` is set; changes to that hardware contract would be easy to break here.
- Partial-hash handling intentionally returns a full 32-byte intermediate digest buffer for SHA224, which is correct for hardware state but non-obvious to callers.

## Test/Build Signals
- Each algorithm template declares `CRYPTO_ALG_ASYNC` and `CRYPTO_ALG_ALLOCATES_MEMORY`, reflecting the staged DMA/block-list behavior used during hashing.
- Build-time coupling is strong: this file requires the `eip93_hash_reqctx` layout, EIP93 register macros, and zero-message digest constants to stay consistent.
- Runtime validation signals include successful digest/HMAC registration, correct export/import behavior, and AEAD/HMAC setup succeeding through `eip93_hmac_setkey()`.
