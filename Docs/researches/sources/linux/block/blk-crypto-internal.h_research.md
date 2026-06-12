# Research: sources/linux/block/blk-crypto-internal.h

## Purpose
`blk-crypto-internal.h` is the internal contract shared by the block-layer crypto implementation files. It defines the mode descriptor used by both hardware and fallback paths, exposes internal keyslot/profile helpers, and provides inline wrappers that collapse to stubs when inline encryption is disabled.

## Important APIs And Data Structures
- `struct blk_crypto_mode`: names a mode and its crypto API cipher string, key size, security strength, and IV size.
- `blk_crypto_modes[]`: extern table defined in `blk-crypto.c`.
- Inline request helpers: `blk_crypto_rq_set_defaults()`, `blk_crypto_rq_is_encrypted()`, `blk_crypto_rq_has_keyslot()`.
- Merge helpers: `bio_crypt_ctx_back_mergeable()`, `bio_crypt_ctx_front_mergeable()`, `bio_crypt_ctx_merge_rq()`.
- Capability / sysfs / keyslot hooks: `blk_crypto_supported()`, `blk_crypto_sysfs_register()`, `blk_crypto_sysfs_unregister()`, `blk_crypto_get_keyslot()`, `blk_crypto_put_keyslot()`, `__blk_crypto_cfg_supported()`, `__blk_crypto_evict_key()`.
- Request helpers bridging to non-inline implementations: `blk_crypto_rq_get_keyslot()`, `blk_crypto_rq_put_keyslot()`, `blk_crypto_free_request()`, `blk_crypto_rq_bio_prep()`.

## Control Flow
This header does not own major runtime control flow; it shapes it. With `CONFIG_BLK_INLINE_ENCRYPTION`, callers get real function declarations and inline wrappers that manipulate request crypt state directly. Without that config, the same APIs collapse to trivial no-op or always-supported stubs so broader block code can compile without scattering preprocessor checks.

The most important runtime effect is capability gating via `blk_crypto_supported()`. In enabled builds, it asks whether the bio’s configuration is natively supported by the target block device. That check is used in the main submission path before deciding whether to fail or route through fallback.

## Dependencies
- Core block types from `linux/bio.h` and `linux/blk-mq.h`.
- Runtime implementations in `blk-crypto.c`, `blk-crypto-profile.c`, `blk-crypto-sysfs.c`, and `blk-crypto-fallback.c`.
- Kconfig feature guards determine whether wrappers are real or stubbed.

## Integration Points
- Included by block core and mq code that need crypto-aware request setup without depending on full implementation details.
- The fallback declarations at the bottom connect generic crypto code to the software fallback implementation.
- Request merge logic elsewhere depends on the compatibility helpers defined here.

## Risks
- Because this header hides config-dependent behavior behind the same API names, it is easy to misread a callsite and assume encryption is enforced even in disabled builds.
- The inline wrappers touch request ownership state directly; any struct layout or lifecycle change in `struct request` must stay synchronized.
- `blk_crypto_supported()` only checks native support here, so callers must understand when to use broader `blk_crypto_config_supported()` vs this narrower path.

## Test/Build Signals
- Build signals: the header is central to `CONFIG_BLK_INLINE_ENCRYPTION` and `CONFIG_BLK_INLINE_ENCRYPTION_FALLBACK` combinations, so compile coverage across both enabled and disabled variants matters.
- Regression signals come from request-merge behavior, keyslot get/put balancing, and whether crypto sysfs registration becomes a no-op or real operation under different configs.
