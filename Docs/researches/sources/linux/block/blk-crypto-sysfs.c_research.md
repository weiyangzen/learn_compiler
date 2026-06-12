# Research: sources/linux/block/blk-crypto-sysfs.c

## Purpose
`blk-crypto-sysfs.c` exports block-device inline-encryption capabilities under `/sys/block/<disk>/queue/crypto/`. It translates a `blk_crypto_profile` into stable read-only sysfs attributes for key type support, DUN width, keyslot count, and per-mode support masks.

## Important APIs And Data Structures
- `struct blk_crypto_kobj`: small wrapper tying a `kobject` to a `blk_crypto_profile`.
- `struct blk_crypto_attr`: attribute with a profile-aware `show()` callback.
- Static attributes: `hw_wrapped_keys`, `max_dun_bits`, `num_keyslots`, `raw_keys`.
- Mode attributes: dynamically initialized `__blk_crypto_mode_attrs[]` and `blk_crypto_mode_attrs[]`.
- Public entry points: `blk_crypto_sysfs_register()` and `blk_crypto_sysfs_unregister()`.

## Control Flow
Boot-time `blk_crypto_sysfs_init()` populates the mode attribute array from `blk_crypto_modes[]`, skipping `BLK_ENCRYPTION_MODE_INVALID`. For each queue that has a `crypto_profile`, `blk_crypto_sysfs_register()` allocates a `blk_crypto_kobj`, binds it to the disk queue kobject as `crypto`, and relies on the ktype’s default groups to expose base attributes plus the `modes/` subgroup.

Visibility is filtered dynamically. `blk_crypto_is_visible()` hides `hw_wrapped_keys` or `raw_keys` if the profile’s `key_types_supported` bitmap does not advertise them. `blk_crypto_mode_is_visible()` hides mode files when the corresponding `modes_supported[]` entry is zero. Reads all funnel through `blk_crypto_attr_show()`, which hands the profile to the attribute-specific callback. Unregistering simply drops the kobject reference.

## Dependencies
- `linux/blk-crypto-profile.h` for the profile definition and capability fields.
- `blk-crypto-internal.h` for access to `blk_crypto_modes[]`.
- The Linux kobject/sysfs infrastructure.

## Integration Points
- Called from disk/queue registration paths when a request queue carries a crypto profile.
- User space tooling or tests can inspect these sysfs files to discover whether inline encryption, wrapped keys, and specific modes are available.
- The mode names come from the same table used by the block crypto core, so sysfs output stays aligned with runtime crypto configuration.

## Risks
- Mode attributes are initialized at boot from a global table, so mismatches between enum ordering and the mode array would corrupt sysfs presentation.
- Registration silently does nothing when no profile exists; callers must not assume the `crypto` directory exists.
- Capability exposure is read-only and direct, so stale profile fields would immediately misrepresent hardware support to user space.

## Test/Build Signals
- Build signals: `BUILD_BUG_ON(BLK_ENCRYPTION_MODE_INVALID != 0)` hardens assumptions about enum layout.
- Runtime signals: registration errors return normal `-ENOMEM` or kobject add failures; sysfs visibility itself is the main observable contract.
- Useful tests verify directory presence/absence, mode file names, wrapped/raw key visibility, and values after driver profile registration.
