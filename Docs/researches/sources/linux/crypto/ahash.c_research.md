# Research: sources/linux/crypto/ahash.c

## Purpose
This file implements the asynchronous hash (`ahash`) frontend for the Linux crypto API. It supports both native ahash algorithms and shash-backed compatibility transforms, handles keying and request dispatch, provides SG and virtual-buffer walking helpers, manages fallback transforms for incompatible request forms, and owns ahash registration/instance logic.

## Important APIs / Data Structures
- Input walking:
  - `crypto_hash_walk_first()`
  - `crypto_hash_walk_done()`
- Shash-bridge helpers:
  - `shash_ahash_update()`
  - `shash_ahash_finup()`
  - `shash_ahash_digest()`
- Main request API:
  - `crypto_ahash_setkey()`
  - `crypto_ahash_init()`
  - `crypto_ahash_update()`
  - `crypto_ahash_finup()`
  - `crypto_ahash_digest()`
  - `crypto_ahash_export*()`
  - `crypto_ahash_import*()`
- Allocation/registration:
  - `crypto_alloc_ahash()`
  - `crypto_clone_ahash()`
  - `crypto_register_ahash()`
  - `ahash_register_instance()`
- Core data-path helpers include `ahash_do_req_chain()`, block-only buffering state stored in request context, and shash descriptors embedded in ahash request contexts.

## Control Flow
- Transform initialization in `crypto_ahash_init_tfm()` chooses one of three models:
  - wrap a shash algorithm as an ahash,
  - allocate a fallback ahash for incompatible request forms,
  - or initialize a native ahash directly.
- `crypto_ahash_setkey()` propagates keys either into the underlying shash or into the native ahash plus its fallback, while maintaining `CRYPTO_TFM_NEED_KEY`.
- Request submission functions first handle shash-backed transforms as a special case, then reject unsafe on-stack async use, then either dispatch directly or enter compatibility/fallback logic.
- `ahash_do_req_chain()` is the key compatibility bridge for virtual-buffer requests hitting algorithms that require SG input. It exports state, switches the request to the fallback transform, runs the needed operation, and, for update-like flows, reimports state back into the original transform.
- Block-only algorithms maintain a trailing partial block buffer in request context. `crypto_ahash_update()` and `crypto_ahash_finup()` splice that buffer into the SG chain as needed, then restore caller-visible request fields after completion.
- Export/import helpers preserve both algorithm state and the block-only partial-buffer tail when necessary.

## Dependencies
- Uses `hash.h` and `scatterwalk` helpers for hash-common metadata and SG traversal.
- Relies on the generic crypto registry/type system in `algapi.c`.
- Bridges to the shash frontend when a synchronous hash implementation is exposed through the ahash API.

## Integration Points
- Concrete async hash implementations register through this file.
- Shash implementations can be surfaced as ahash transforms without duplicating algorithm code.
- AF_ALG hash support in `algif_hash.c` ultimately drives requests through this API.
- Template-created hash instances use `ahash_register_instance()`.

## Risks
- The fallback/state-export path is complex and depends on algorithms correctly implementing export/import semantics.
- Block-only buffering mutates request SG pointers and lengths temporarily; bugs there can corrupt caller-visible request state or produce incorrect digests.
- `CRYPTO_TFM_NEED_KEY` handling is security-critical for keyed hashes.
- Cloning transforms is subtle because both shash-backed and fallback-backed variants need special duplication behavior.

## Test / Build Signals
- Built when `CONFIG_CRYPTO_HASH2` is enabled as part of `crypto_hash.o`.
- Module metadata identifies it as the asynchronous hash type provider.
- Exported bridge helpers and clone support indicate broad use by other kernel subsystems and by AF_ALG.
- The presence of block-only and fallback logic makes mixed SG/virtual/request-size test coverage especially important.
