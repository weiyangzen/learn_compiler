# Research: sources/linux/drivers/md/persistent-data/dm-block-manager.c

## Purpose
This file implements the lowest persistent-data IO layer. It wraps dm-bufio buffers as `dm_block` objects, adds validator enforcement, optional debug locking, read-only mode, dirty marking, flushing, prefetch, and checksumming.

## Important APIs/data structures
`struct dm_block_manager` owns a `dm_bufio_client` and read-only flag. `struct buffer_aux` stores the current validator and write-lock state. Debug builds add `block_lock`, holders, waiters, and optional stack traces. Exported APIs include block-manager create/destroy/reset, block location/data, read/write/try/zero locks, unlock, flush, prefetch, read-only toggles, and `dm_bm_checksum`.

## Control flow
Locks fetch or create a dm-bufio buffer, acquire the per-buffer lock, validate with the requested validator, and return a `dm_block`. Unlock marks write-locked buffers dirty and releases dm-bufio. The write callback lets validators prepare checksums immediately before writeback.

## Dependencies
It depends on `dm-block-manager.h`, `dm-persistent-data-internal.h`, dm-bufio, crc32c, module support, rwsems/spinlocks, and device-mapper logging.

## Integration points
All higher persistent-data layers acquire metadata blocks through this manager, often through the transaction manager.

## Risks
Validator mismatches return `-EINVAL`; inconsistent validator use can break shared buffers. Read-only mode blocks write locks and flush. Recursive locking is caught only in debug configuration.

## Test/build signals
Tests should exercise validator check/write callbacks, zero write locks, dirty flush, try-lock `-EWOULDBLOCK`, read-only `-EPERM`, and checksum stability.
