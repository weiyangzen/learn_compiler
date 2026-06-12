# Research: sources/linux/block/blk-crypto-profile.c

## Purpose
`blk-crypto-profile.c` implements generic inline-encryption profile management for block devices. It gives low-level drivers a device-independent keyslot cache, reference counting, capability checks, key eviction, and reprogramming logic while delegating hardware-specific operations through `profile->ll_ops`.

## Important APIs And Data Structures
- `struct blk_crypto_profile`: driver-owned capability and keyslot-management object referenced from `request_queue->crypto_profile`.
- Private `struct blk_crypto_keyslot`: tracks slot references, idle/LRU membership, hash linkage, bound key, and parent profile.
- Profile lifecycle APIs: `blk_crypto_profile_init()`, `devm_blk_crypto_profile_init()`, `blk_crypto_profile_destroy()`, `blk_crypto_register()`.
- Keyslot APIs: `blk_crypto_get_keyslot()`, `blk_crypto_put_keyslot()`, `blk_crypto_keyslot_index()`.
- Capability / maintenance APIs: `__blk_crypto_cfg_supported()`, `__blk_crypto_evict_key()`, `blk_crypto_reprogram_all_keys()`, `blk_crypto_derive_sw_secret()`, `blk_crypto_import_key()`.
- Locking helpers: `blk_crypto_hw_enter()` / `blk_crypto_hw_exit()` pair PM-runtime resume with `profile->lock`.

## Control Flow
Initialization begins with `blk_crypto_profile_init()`, which zeroes the profile, creates a dedicated lockdep class, allocates slots and a hash table when `num_slots > 0`, builds the idle-slot list, and initializes synchronization primitives. `devm_blk_crypto_profile_init()` wraps the same setup in managed-device teardown.

At runtime, `blk_crypto_get_keyslot()` first takes a read lock and looks for an existing slot already programmed with the target key. If none exists, it upgrades to the hardware lock path, waits for an idle slot if necessary, programs the key through `profile->ll_ops.keyslot_program`, adds the slot to the per-key hash bucket, sets the refcount, and removes it from the idle/LRU list. `blk_crypto_put_keyslot()` decrements the slot refcount and returns it to the idle list when the last user drops it.

Eviction via `__blk_crypto_evict_key()` either calls a no-slot device hook directly or finds the matching keyslot, verifies it is not still referenced, asks the low-level driver to evict it, and unlinks the key even on error so callers may free the key. `blk_crypto_reprogram_all_keys()` walks all populated slots after hardware reset and reissues `keyslot_program()` without PM-runtime resume.

## Dependencies
- `linux/blk-crypto-profile.h` for public profile definitions and ll_ops.
- PM runtime and rwsems for safe hardware access during programming and eviction.
- `blk-crypto-internal.h` for errno/status conversion and shared declarations.
- `blk-integrity.h` for the registration-time exclusion of integrity plus hardware inline encryption.

## Integration Points
- Storage drivers construct profiles, fill capability bitmaps and `ll_ops`, then attach them to a queue with `blk_crypto_register()`.
- `blk-crypto.c` request helpers call into `blk_crypto_get_keyslot()` and `blk_crypto_put_keyslot()`.
- `blk-crypto-sysfs.c` exports profile capabilities from the same profile object.
- The fallback implementation also uses this generic keyslot manager by creating its own software-backed profile.

## Risks
- Slot reuse correctness depends on lock ordering, hash membership, and idle-list transitions staying consistent; bugs here would lead to stale keys or duplicate programming.
- PM-runtime resume occurs before taking `profile->lock` to avoid recursive reprogramming lock cycles; changing that ordering is risky.
- Eviction logs but does not recover from low-level hardware failures, so the in-memory view may diverge from actual device state if drivers misbehave.
- Integrity and hardware inline encryption are intentionally mutually exclusive; bypassing that guard would produce unsupported behavior.

## Test/Build Signals
- Build signals: exported symbols indicate this file is part of the stable internal block-driver interface and must build cleanly across drivers with and without keyslots.
- Runtime signals: warnings on busy key eviction or reprogram errors, plus PM-runtime interactions during reset testing.
- Good tests cover keyslot sharing, contention with more keys than slots, reset/reprogram flows, wrapped-key helper hooks, and registration rejection when integrity is enabled.
