# Research: sources/linux/block/blk-crypto-fallback.c

## Purpose
`blk-crypto-fallback.c` implements the software fallback when a block device cannot perform inline encryption natively. It preallocates crypto transforms, bounce pages, and fallback crypto contexts so encrypted I/O can still proceed without allocating from atomic or reclaim-sensitive paths.

## Important APIs And Data Structures
- `struct bio_fallback_crypt_ctx`: extends `bio_crypt_ctx` with saved iter state, deferred decrypt work, and original bio callbacks.
- `struct blk_crypto_fallback_keyslot`: per-slot software keyslot state with active mode and one `crypto_sync_skcipher` transform per mode.
- Global fallback objects: `blk_crypto_fallback_profile`, `blk_crypto_keyslots`, `blk_crypto_wq`, `blk_crypto_bounce_page_pool`, `enc_bio_set`.
- Key APIs: `blk_crypto_fallback_bio_prep()`, `blk_crypto_fallback_start_using_mode()`, `blk_crypto_fallback_evict_key()`.
- Low-level profile ops: `blk_crypto_fallback_keyslot_program()` and `blk_crypto_fallback_keyslot_evict()`.

## Control Flow
Initialization is lazy. `blk_crypto_fallback_start_using_mode()` is called before data-path use, ensures global fallback init has happened, allocates one skcipher transform per keyslot for the requested mode, then publishes readiness with release semantics in `tfms_inited[]`.

For writes, `blk_crypto_fallback_bio_prep()` calls `blk_crypto_fallback_encrypt_bio()` and consumes the bio. That path gets a fallback keyslot, then `__blk_crypto_fallback_encrypt_bio()` allocates encrypted bounce bios, copies sector and blkcg metadata, encrypts each data unit page-by-page using DUN-derived IVs, and submits one or more encrypted bios. Completion runs through `blk_crypto_fallback_encrypt_endio()`, which frees bounce pages, propagates status to the source bio, and completes the original bio.

For reads, `blk_crypto_fallback_bio_prep()` allocates a fallback context, saves the original `bi_private` and `bi_end_io`, installs `blk_crypto_fallback_decrypt_endio()`, and frees the original bio crypto context so the rest of the stack sees a normal bio. On completion, `blk_crypto_fallback_decrypt_endio()` restores the original callback and either fails fast or queues work to `blk_crypto_fallback_decrypt_bio()`, which decrypts in place and then ends the bio.

## Dependencies
- Linux crypto API: `crypto/skcipher.h`, `crypto_alloc_sync_skcipher()`, setkey, encrypt/decrypt calls.
- Block crypto core/profile helpers from `blk-crypto.c`, `blk-crypto-profile.c`, and `blk-crypto-internal.h`.
- Memory pools and biosets to avoid deadlock-prone allocation in I/O paths.
- Workqueues for deferred read-side decryption because bio end I/O can run in atomic context.

## Integration Points
- Called by `__blk_crypto_submit_bio()` when the hardware profile cannot satisfy a raw-key crypto configuration.
- Reuses generic blk-crypto keyslot management through `blk_crypto_profile_init()` and `blk_crypto_get_keyslot()`.
- Preserves blkcg association on encrypted bounce bios with `bio_clone_blkg_association()`.
- Explicitly does not support combining blk-integrity with blk-crypto fallback; the file documents that the submitted bios should look unencrypted to the rest of the stack except integrity is unsupported.

## Risks
- Mode startup is a strict prerequisite; if upper layers skip `blk_crypto_start_using_key()`, data-path writes fail with a warning.
- The write path rewrites bios into per-page bounce bios, so segment alignment and data-unit alignment bugs can silently corrupt data or cause invalid I/O.
- Keyslot/tfm state uses lockless publish/consume via acquire-release barriers; mistakes there would manifest as transient NULL transforms.
- Resource sizing is module-param driven. Too-small mempools or bounce pools can increase pressure or fail under concurrency.

## Test/Build Signals
- Build signals: depends on crypto API algorithms for each blk-crypto mode; missing algorithms surface as `-ENOPKG` and rate-limited warnings.
- Runtime signals: warnings on invalid alignment, missing pre-started modes, or setkey failures; module parameters expose pool sizing for stress testing.
- High-value tests are read/write encrypted bio paths, multi-bio splitting, fault injection on crypto allocation / I/O errors, and concurrency across multiple modes and keyslots.
