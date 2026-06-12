# Research: sources/linux/include/linux/blk-crypto-profile.h

## Purpose
`blk-crypto-profile.h` defines the device capability and low-level operation contract for block inline encryption hardware. It describes what crypto modes and key types a device supports and how the block layer programs, evicts, imports, generates, prepares, and derives keys.

## Important APIs/Data Structures
- `struct blk_crypto_ll_ops`: driver callbacks for `keyslot_program`, `keyslot_evict`, `derive_sw_secret`, `import_key`, `generate_key`, and `prepare_key`.
- `struct blk_crypto_profile`: public capability fields (`ll_ops`, `max_dun_bytes_supported`, `key_types_supported`, `modes_supported`, optional PM `dev`) plus private keyslot management state.
- Initialization and teardown: `blk_crypto_profile_init()`, `devm_blk_crypto_profile_init()`, `blk_crypto_profile_destroy()`.
- Keyslot and key management: `blk_crypto_keyslot_index()`, `blk_crypto_reprogram_all_keys()`, `blk_crypto_import_key()`, `blk_crypto_generate_key()`, `blk_crypto_prepare_key()`.
- Capability composition: `blk_crypto_intersect_capabilities()`, `blk_crypto_has_capabilities()`, and `blk_crypto_update_capabilities()`.

## Control Flow
Drivers initialize a profile with supported modes, DUN width, key types, and callbacks. The block crypto core serializes low-level operations with `profile->lock`, optionally runtime-resumes `profile->dev`, and manages keyslot idle lists and hash lookup when hardware slots exist. Layered devices intersect child capabilities to publish only combinations supported throughout the stack.

## Dependencies
This header includes `linux/bio.h` and `linux/blk-crypto.h`. It uses `struct device`, wait queues, lists, spinlocks, `rw_semaphore`, hlist tables, and `struct blk_crypto_keyslot` defined in the block crypto implementation.

## Integration Points
`blkdev.h` exposes `blk_crypto_register()` for registering a profile with a request queue, and `blk-crypto.h` uses profiles to decide whether bios can be submitted natively or need fallback. Storage drivers with inline encryption provide these callbacks; device-mapper or layered block drivers combine child profiles.

## Risks
The callback contract is strict: functions may sleep, are serialized, and should not run while the device is runtime-suspended. Keyslot operations are guaranteed not to target in-use slots, so violations likely indicate caller or driver lifetime bugs. Hardware-wrapped key support requires correct error reporting, especially `-EBADMSG` for invalid wrapped keys.

## Test/Build Signals
Build with `CONFIG_BLK_INLINE_ENCRYPTION` and representative drivers. Runtime signals include successful key programming/eviction across suspend and resume, capability intersection behaving for stacked devices, and no keyslot leaks under repeated encrypted I/O.
