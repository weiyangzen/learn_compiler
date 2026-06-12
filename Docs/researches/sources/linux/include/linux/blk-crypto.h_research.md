# Research: sources/linux/include/linux/blk-crypto.h

## Purpose
`blk-crypto.h` defines the bio-facing inline encryption API for the block layer. It models encryption modes, key types, immutable keys, per-bio crypto context, capability checks, fallback submission, and cloning of crypto metadata.

## Important APIs/Data Structures
- Enums: `enum blk_crypto_mode_num` for algorithms and `enum blk_crypto_key_type` for raw versus hardware-wrapped keys.
- Limits: `BLK_CRYPTO_MAX_RAW_KEY_SIZE`, `BLK_CRYPTO_MAX_HW_WRAPPED_KEY_SIZE`, `BLK_CRYPTO_MAX_ANY_KEY_SIZE`, `BLK_CRYPTO_SW_SECRET_SIZE`, `BLK_CRYPTO_MAX_IV_SIZE`, `BLK_CRYPTO_DUN_ARRAY_SIZE`.
- `struct blk_crypto_config`: crypto mode, data unit size, DUN bytes, and key type.
- `struct blk_crypto_key`: immutable key configuration plus key bytes and size.
- `struct bio_crypt_ctx`: per-bio key pointer and DUN array.
- API: `bio_crypt_set_ctx()`, `bio_crypt_dun_is_contiguous()`, `blk_crypto_init_key()`, `blk_crypto_start_using_key()`, `blk_crypto_evict_key()`, capability checks, `blk_crypto_derive_sw_secret()`, `blk_crypto_submit_bio()`, and `bio_crypt_clone()`.

## Control Flow
When inline encryption is enabled, bios can carry `bi_crypt_context`. `blk_crypto_submit_bio()` submits directly if there is no context or if `__blk_crypto_submit_bio()` succeeds in preparing native hardware support; otherwise fallback encryption/decryption is used before final submission. Clone helpers copy crypto context only when the source bio has one. With `CONFIG_BLK_INLINE_ENCRYPTION` disabled, context accessors return false or NULL and most feature APIs are omitted.

## Dependencies
The header includes `linux/minmax.h`, `linux/types.h`, UAPI block crypto definitions, then `linux/blk_types.h` and `linux/blkdev.h` after defining crypto structures. It depends on `struct bio`, `struct block_device`, `gfp_t`, and the block submission API.

## Integration Points
`blk_types.h` embeds `struct bio_crypt_ctx *bi_crypt_context` in `struct bio` when configured. `blk-mq.h` embeds crypto context and keyslot pointers in `struct request`. `blk-crypto-profile.h` provides device capability and keyslot operations used by these APIs.

## Risks
`struct blk_crypto_key` is immutable and must outlive all bios and device keyslot use; premature free or missing eviction is a correctness and security bug. DUN contiguity and data unit size must match filesystem and device expectations. Disabled-config stubs can hide feature usage unless callers also gate behavior correctly.

## Test/Build Signals
Build with and without `CONFIG_BLK_INLINE_ENCRYPTION`. Runtime tests should cover encrypted reads and writes, bio splitting/cloning, fallback paths, key eviction, and hardware-wrapped key derivation where supported.
