# Research: sources/linux/kernel/crash_dump_dm_crypt.c

## Purpose
This file preserves dm-crypt keys across kexec/kdump by collecting configured logon keys into a compact crash-image buffer and restoring them into the user keyring in the dump kernel. It exposes a configfs interface for selecting keys, reusing previously saved keys, and triggering restore in a kdump kernel.

## Important APIs and Data Structures
- `struct dm_crypt_key` stores a key size, description, and up to `KEY_SIZE_MAX` bytes of key data.
- `struct keys_header` stores `total_keys` followed by a counted flexible array of `dm_crypt_key` entries.
- `dm_crypt_keys_addr` is an exported early-parameter-controlled address for dump-kernel restore.
- `dm_crypt_keys_read()` is a weak architecture-overridable old-memory reader.
- Configfs types `config_key_type`, `config_keys_type`, and `kdump_config_keys_type` expose key description, key count/reuse, and restore attributes.
- `crash_load_dm_crypt_keys(struct kimage *image)` adds the key header buffer to a crash kexec image.

## Control Flow
Normal-kernel setup creates configfs items under `crash_dm_crypt_keys`. Each item stores a key description. When a crash image is loaded, `crash_load_dm_crypt_keys()` either reuses an existing `keys_header` or calls `build_keys_header()`, which walks configfs children, validates descriptions, requests each logon key, copies payload bytes, and builds the buffer. The buffer is passed to `kexec_add_buffer()`, and the physical address and size are recorded in the crash image.

In the dump kernel, `dmcryptkeys=` sets `dm_crypt_keys_addr`. The kdump configfs type exposes `restore`; writing it calls `restore_dm_crypt_keys_to_thread_keyring()`, which reads the saved header from old memory, allocates local storage, and creates/updates user keys in the user keyring.

## Dependencies
The file depends on Linux keyrings, logon/user key payload handling, configfs, kexec buffer loading, crash dump old-memory reads, encrypted-memory platform attributes, and architecture crash-memory protection helpers. It also uses `kexec_crash_image` when reusing keys from crash-reserved memory.

## Integration Points
Kexec image loading calls `crash_load_dm_crypt_keys()` to include keys. Boot command line `dmcryptkeys=` tells the dump kernel where to read old keys. Userspace configures keys through configfs by creating items and writing descriptions, and dump-kernel userspace triggers restore through the `restore` attribute.

## Risks
Key material is intentionally copied into crash-reserved memory, so confidentiality relies on correct crash memory protection and cleanup expectations. `key_count` is global and updated by configfs item lifetime; concurrency around configfs iteration and global `keys_header` reuse needs care. `config_keys_make_item()` checks `key_count > KEY_NUM_MAX`, which permits creation when `key_count == KEY_NUM_MAX` before increment, potentially exceeding the documented maximum by one. Restore reads must validate old-memory contents because corrupted `total_keys` or key sizes can affect allocation and key creation.

## Test and Build Signals
Build requires keyring, configfs, kexec/crash dump support, and optionally architecture old-memory overrides. Runtime signals include creating configfs key entries, loading a crash kernel, verifying `image->dm_crypt_keys_addr` is set, booting a dump kernel with `dmcryptkeys=`, writing restore, and checking restored user keys. Failure logs use `kexec_dprintk()`, `pr_warn()`, and `pr_err()`.
