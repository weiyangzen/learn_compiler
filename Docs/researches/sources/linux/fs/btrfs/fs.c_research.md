# Research: sources/linux/fs/btrfs/fs.c

## Purpose

`fs.c` provides core Btrfs filesystem utility logic shared by other subsystems: checksum type metadata and calculation, block-size support checks, exclusive-operation state transitions, and thread-safe superblock feature flag updates. It is small but central because it defines how callers encode supported checksum algorithms, gate incompatible operations, and persist feature-bit changes.

## Important APIs/Data Structures

- `btrfs_csums[]` maps checksum type ids to digest size and display name.
- Checksum metadata APIs: `btrfs_csum_type_size()`, `btrfs_super_csum_size()`, `btrfs_super_csum_name()`, and `btrfs_get_num_csums()`.
- Checksum calculation APIs: `btrfs_csum()`, `btrfs_csum_init()`, `btrfs_csum_update()`, and `btrfs_csum_final()`.
- Block-size API: `btrfs_supported_blocksize()`.
- Exclusive operation APIs: `btrfs_exclop_start()`, `btrfs_exclop_start_try_lock()`, `btrfs_exclop_start_unlock()`, `btrfs_exclop_finish()`, and `btrfs_exclop_balance()`.
- Feature flag APIs: `__btrfs_set_fs_incompat()`, `__btrfs_clear_fs_incompat()`, `__btrfs_set_fs_compat_ro()`, and `__btrfs_clear_fs_compat_ro()`.

## Control Flow

Checksum callers either calculate a one-shot digest with `btrfs_csum()` or initialize a `struct btrfs_csum_ctx`, feed data through `btrfs_csum_update()`, and finish through `btrfs_csum_final()`. The switch statements support CRC32C, xxhash64, SHA-256, and BLAKE2b. Unsupported types hit `BUG()` because checksum type validation is expected earlier at mount time.

`btrfs_supported_blocksize()` asserts the input is a power-of-two block size within Btrfs min/max bounds. It accepts page size, 4K, and minimum block size unconditionally. With `CONFIG_BTRFS_EXPERIMENTAL`, it allows more sizes except highmem block-size-greater-than-page-size cases.

Exclusive-operation flow is guarded by `fs_info->super_lock`. `btrfs_exclop_start()` succeeds only from `BTRFS_EXCLOP_NONE`. `btrfs_exclop_start_try_lock()` keeps the lock held on success when the requested operation is compatible with the currently running one, and callers must pair it with `btrfs_exclop_start_unlock()` and `btrfs_exclop_finish()`. `btrfs_exclop_balance()` transitions balance between running and paused states and warns on invalid requests.

Feature flag updates use a double-check pattern around `super_lock`: read current flags, lock, re-read, update if still needed, log the change, unlock, and set `BTRFS_FS_FEATURE_CHANGED`. The compat-ro and incompat paths mirror each other.

## Dependencies

The file includes `messages.h`, `fs.h`, `accessors.h`, and `volumes.h`. It relies on crypto/hash implementations referenced by `fs.h`: CRC32C, xxhash64, SHA-256, and BLAKE2b. It uses Btrfs superblock accessor functions for csum type and feature flags, `fs_info->super_copy`, `fs_info->super_lock`, `fs_info->flags`, and `fs_info->fs_devices->fsid_kobj`.

## Integration Points

- Superblock validation and mount code use checksum metadata helpers and feature support information declared in `fs.h`.
- Metadata and data checksum code use one-shot or streaming checksum helpers.
- Sysfs observes exclusive-operation changes via `sysfs_notify()` in `btrfs_exclop_finish()`.
- Device management, balance, replace, resize, and swap activation use exclusive-operation state.
- Feature-enable paths such as free-space tree creation call compat-ro setters; extended inode refs and other features call incompat setters.

## Risks

- Checksum switch defaults call `BUG()`, so callers must ensure checksum type is already validated.
- `btrfs_exclop_start_try_lock()` intentionally returns with `super_lock` held on success. Missing the paired unlock would deadlock future superblock state operations.
- Feature flag updates set `BTRFS_FS_FEATURE_CHANGED` outside the lock after mutation; callers must commit or otherwise propagate changed superblock state through normal transaction paths.
- Block-size support differs under `CONFIG_BTRFS_EXPERIMENTAL` and `CONFIG_HIGHMEM`, so build configuration changes accepted mount formats.
- Balance exclusive-operation transitions use assertions for expected state and warnings for invalid inputs; incorrect callers may leave user-visible exclusive operation state inconsistent.

## Test/Build Signals

- Build coverage must include all checksum context union members declared in `fs.h`.
- Runtime checksum validation should reject unknown types before these helpers run.
- Sysfs `exclusive_operation` updates after `btrfs_exclop_finish()` are an observable signal.
- Feature flag changes log informational messages and set `BTRFS_FS_FEATURE_CHANGED`.
- Block-size support behavior is configuration dependent and should be tested under normal, debug, experimental, and highmem-relevant builds where applicable.
