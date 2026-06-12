# Research: sources/linux/drivers/md/dm-verity-target.c

## Purpose
`dm-verity-target.c` implements the device-mapper `verity` target for transparent read-only block integrity checking. It maps reads to a data device, verifies data blocks against a Merkle hash tree on a hash device, handles corruption and I/O error policies, optionally uses FEC and root-hash signatures, and exposes status and security metadata.

## Important APIs/Data Structures
- `struct dm_verity` and `struct dm_verity_io` are defined in `dm-verity.h` and populated here.
- `verity_ctr()` parses the table, opens devices, configures hash algorithm/salt/tree geometry, initializes bufio, mempools, workqueue, optional FEC, and optional signature state.
- `verity_map()` rewrites read bios to the data device, installs `verity_end_io()`, initializes per-bio state, and submits the bio.
- `verity_end_io()`, `verity_work()`, and `verity_bh_work()` schedule verification in a high-priority workqueue or optional BH workqueue path.
- `verity_hash()`, `verity_hash_for_block()`, `verity_verify_level()`, `verity_verify_io()`, and pending-block helpers implement hash calculation and tree traversal.
- Error/status helpers include `verity_handle_err()`, `verity_handle_data_hash_mismatch()`, `verity_finish_io()`, `verity_status()`, `verity_postsuspend()`, `verity_dtr()`, and exported `dm_verity_get_mode()`, `dm_verity_get_root_digest()`, `dm_is_verity_target()`.

## Control Flow
Construction requires a read-only table, ten mandatory arguments, and optional feature arguments. The constructor parses version, data/hash devices, block sizes, block counts, hash start, algorithm, root digest, salt, optional FEC and signature options, computes hash-tree levels and block ranges, creates bufio and verification workqueue, and registers per-I/O data size. Mapping rejects writes, unaligned I/O, and out-of-range reads; valid reads are submitted to the data device. On data-bio completion, verification hashes data blocks, walks the hash tree through dm-bufio, optionally batches two pending blocks for optimized SHA-256, handles mismatches according to mode, tries FEC when configured, and finally completes the original bio.

## Dependencies
This file depends on device-mapper target APIs, dm-bufio, dm-io, Linux crypto shash/SHA-256 helpers, workqueues including optional BH workqueue use, mempools, block-device APIs, security hooks, and optional local modules `dm-verity-fec` and `dm-verity-verify-sig`.

## Integration Points
The target is registered as `verity` with singleton and immutable features. FEC hooks are called during construction, verification, status, finish, and destructor paths. Signature hooks verify the supplied root hash and expose root-hash signature data to LSMs through `security_bdev_setintegrity()` when security support is enabled. LoadPin uses exported target inspection helpers. Device-mapper calls map, status, postsuspend, prepare_ioctl, iterate_devices, io_hints, and preresume callbacks.

## Risks
This is security-critical code: accepting writes, skipping hash verification, mishandling root digest parsing, or incorrectly treating FEC output as trusted would break integrity guarantees. Table parsing is overflow-prone and contains many explicit checks for shifts, sizes, and device bounds. Error modes differ significantly: logging continues, EIO fails, restart and panic are fail-closed. Workqueue/BH fallback must avoid sleeping in atomic context. The validated-block cache and prefetch paths improve performance but must not mark unverified data valid.

## Test/Build Signals
`drivers/md/Makefile` builds `dm-verity.o` from `dm-verity-target.o`, plus optional FEC and signature objects. Kconfig symbol is `CONFIG_DM_VERITY`. Validation includes kernel build with SHA-256 and generic shash paths, valid and invalid table arguments, read verification success, data/hash corruption in every error mode, readahead behavior, suspend cleanup, status output, FEC enabled/disabled builds, root-hash signature enabled/disabled builds, and security/LoadPin integration when configured.
