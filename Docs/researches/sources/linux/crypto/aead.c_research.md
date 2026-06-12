# Research: sources/linux/crypto/aead.c

## Purpose
This file provides the generic authenticated-encryption-with-associated-data frontend for the Linux crypto API. It wraps per-algorithm implementations with common transform initialization, key/authsize validation, type registration, user/proc reporting, and instance registration support.

## Important APIs / Data Structures
- `crypto_aead_setkey()`, `crypto_aead_setauthsize()`, `crypto_aead_encrypt()`, and `crypto_aead_decrypt()` are the public AEAD entry points.
- `crypto_aead_type` is the frontend descriptor used by allocation and registration.
- `crypto_alloc_aead()` and `crypto_alloc_sync_aead()` allocate transforms.
- `crypto_register_aead()`, `crypto_unregister_aead()`, and `aead_register_instance()` expose registration paths.
- `setkey_unaligned()` handles callers whose key buffer violates the algorithm alignment mask.

## Control Flow
- `crypto_aead_init_tfm()` runs when a transform is created. It marks the transform as needing a key, seeds the request size from the algorithm metadata, sets the default authsize to the algorithm maximum, installs an exit hook if needed, and invokes the algorithm-specific init callback.
- `crypto_aead_setkey()` either calls the algorithm directly or copies the key into an aligned bounce buffer first. On failure it preserves `CRYPTO_TFM_NEED_KEY`; on success it clears that flag.
- `crypto_aead_setauthsize()` validates the requested tag size against the algorithm maximum and optionally lets the algorithm enforce tighter constraints.
- `crypto_aead_encrypt()` and `crypto_aead_decrypt()` are thin wrappers that enforce `NEED_KEY`, and for decrypt additionally require `cryptlen >= authsize`, before dispatching to the algorithm methods.
- Registration flows through `aead_prepare_alg()`, which validates size bounds, fills defaults like `chunksize`, and stamps the algorithm with the AEAD type bits before `crypto_register_alg()`.

## Dependencies
- Uses `crypto/internal/aead.h` for the AEAD contract and `internal.h` for core crypto registration helpers.
- Optionally integrates with `/proc` reporting and `CONFIG_CRYPTO_USER` netlink reporting.
- Relies on the generic crypto registry in `algapi.c`.

## Integration Points
- Any concrete AEAD algorithm, such as `aegis128-core.c`, registers through this frontend.
- Template-created AEAD instances use `aead_register_instance()`.
- `crypto_alloc_sync_aead()` specifically filters out async implementations and enforces `MAX_SYNC_AEAD_REQSIZE`.
- User-space crypto reporting hooks feed the crypto userspace configuration API when enabled.

## Risks
- Mismanaging `CRYPTO_TFM_NEED_KEY` would allow requests to run with an unset or invalid key.
- Authsize negotiation is split between generic range checks and optional algorithm callbacks; subtle tag-size constraints must be enforced in the algorithm.
- Sync allocation has a hard request-size ceiling; exceeding it turns into allocation failure rather than degraded operation.
- Alignment handling copies sensitive key material into a temporary buffer, so secure cleanup via `kfree_sensitive()` is important.

## Test / Build Signals
- Built when `CONFIG_CRYPTO_AEAD2` is enabled.
- Module metadata identifies it as the AEAD type provider.
- Exported symbols are consumed broadly by concrete AEAD implementations and templates.
- Optional proc/user-report code paths imply both kernel-internal and userspace-facing validation surfaces.
