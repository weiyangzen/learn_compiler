# Research: sources/linux/drivers/md/persistent-data/dm-block-manager.h

## Purpose
This header declares the block manager API used by persistent-data metadata structures. It abstracts metadata block access, validation, locking, flushing, prefetching, and checksumming.

## Important APIs/data structures
`dm_block_t` is a 64-bit block number. `struct dm_block` is opaque and exposes `dm_block_location` and `dm_block_data`. `struct dm_block_manager` is opaque. `struct dm_block_validator` provides `prepare_for_write` and `check` hooks used for metadata checksums and structural validation.

## Control flow
Clients create a manager for a block device and block size, then lock blocks for read or write. Write-locked data becomes persistent after unlock and flush. `dm_bm_write_lock_zero` bypasses the disk read when the caller will overwrite a whole block.

## Dependencies
The header depends on Linux types and block device declarations. Implementations rely on dm-bufio and CRC support selected by Kconfig.

## Integration points
The transaction manager builds copy-on-write semantics on this API. Btree, array, and space-map files provide validators that plug into the validator contract.

## Risks
Validators must be used consistently per buffer. Callers must not rely on dirty data being written until flush/commit. The comment mentions a `dm_bm_flush_and_unlock` read-only restriction, but the declared API has `dm_bm_flush`; users should follow actual prototypes.

## Test/build signals
Header consistency is checked by compiling all persistent-data objects. Behavioral tests should cover lock pairing, read-only transitions, validator mismatch handling, and checksum verification.
