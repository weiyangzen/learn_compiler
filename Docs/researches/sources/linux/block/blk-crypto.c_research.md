# Research: sources/linux/block/blk-crypto.c

## Purpose
`blk-crypto.c` is the common block-layer crypto core. It defines the supported encryption modes, manages `bio_crypt_ctx` allocation and cloning, validates and initializes blk-crypto keys, prepares requests for keyslot acquisition, and decides whether bios go through native inline encryption or the software fallback.

## Important APIs And Data Structures
- `blk_crypto_modes[]`: canonical mode table mapping mode IDs to names, cipher strings, key sizes, strength, and IV sizes.
- `bio_crypt_ctx_pool` and `bio_crypt_ctx_cache`: preallocated context storage for bios and requests.
- Context APIs: `bio_crypt_set_ctx()`, `__bio_crypt_free_ctx()`, `__bio_crypt_clone()`, `__bio_crypt_advance()`, `bio_crypt_dun_increment()`, `bio_crypt_dun_is_contiguous()`.
- Request APIs: `bio_crypt_rq_ctx_compatible()`, `bio_crypt_ctx_mergeable()`, `__blk_crypto_rq_get_keyslot()`, `__blk_crypto_rq_put_keyslot()`, `__blk_crypto_free_request()`, `__blk_crypto_rq_bio_prep()`.
- Key / capability APIs: `blk_crypto_init_key()`, `blk_crypto_config_supported_natively()`, `blk_crypto_config_supported()`, `blk_crypto_start_using_key()`, `blk_crypto_evict_key()`.

## Control Flow
Module initialization preallocates `bio_crypt_ctx` objects so bios can attach crypto metadata without sleeping failures in normal reclaim-capable paths. `bio_crypt_set_ctx()` attaches a key and DUN to a bio; clone and free helpers keep that metadata reference-free and pool-backed.

During merge and dispatch, compatibility helpers compare keys and DUN continuity. `__blk_crypto_rq_bio_prep()` copies the first bio crypto context into `request->crypt_ctx`, and `__blk_crypto_rq_get_keyslot()` later asks the queue’s crypto profile for a programmed slot if needed.

`__blk_crypto_submit_bio()` is the key dispatch decision point. It rejects encrypted bios with no data, then checks whether the target block device natively supports the configuration. If not and fallback is enabled, it hands the bio to `blk_crypto_fallback_bio_prep()`; otherwise it completes the bio with `BLK_STS_NOTSUPP`.

Key lifecycle flows through `blk_crypto_init_key()` and `blk_crypto_start_using_key()`. The former validates key type, key length, DUN size, and power-of-two data-unit size before copying key bytes into `struct blk_crypto_key`. The latter ensures either native support exists or the fallback mode has been fully initialized before data-path use. `blk_crypto_evict_key()` mirrors that decision at teardown.

## Dependencies
- Core block types and the internal crypto header.
- `blk-crypto-profile.c` for keyslot allocation/eviction.
- Optional `blk-crypto-fallback.c` when raw-key fallback is enabled.
- User-facing ioctl support in the lower half of the file for wrapped-key import and related operations.

## Integration Points
- The main block submission path in `blk-core.c` checks `bio_has_crypt_ctx()` and uses these helpers before dispatch.
- Request-merge and request-free paths in blk-mq rely on the context compatibility and teardown helpers.
- Storage drivers expose native support via `request_queue->crypto_profile`; otherwise the fallback path bridges to the crypto API.

## Risks
- Crypto context pools are shared infrastructure; underprovisioning can cause `-ENOMEM` in cloning or request prep when callers use non-reclaim masks.
- DUN arithmetic is multi-limb and security-sensitive; off-by-one or wraparound handling bugs would corrupt encryption sequencing.
- `blk_crypto_start_using_key()` must stay off the hot path because it may allocate transforms; misuse there can deadlock.
- The distinction between native support, generic support, and fallback-only raw-key support is easy to misuse at callsites.

## Test/Build Signals
- Build signals: mode table and key validation cover multiple algorithms and wrapped-key support branches.
- Runtime signals: rate-limited warnings for unsupported wrapped keys or disabled fallback; request-free warnings if keyslots were not released before teardown.
- Strong tests include DUN increment/mergeability cases, key validation edge cases, native vs fallback routing, and request lifecycle balancing of keyslot get/put.
