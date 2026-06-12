# Research: sources/linux/mm/memfd_luo.c

## Purpose

`memfd_luo.c` implements Live Update Orchestrator file preservation support for shmem-backed memfds across kexec. It serializes selected memfd state into KHO-preserved memory, pins and preserves all file folios, freezes the shmem inode during preservation, restores a new memfd in the next kernel, reinserts restored folios into the page cache, reapplies file seals, and cleans up preserved memory on success, failure, or discard.

The file explicitly preserves only contents, size, file position, status flags implied by memfd allocation, and supported seals. Hugetlb memfds are rejected because `can_preserve` only accepts anonymous shmem files.

## Important APIs/Data Structures

- Liveupdate callbacks:
  - `memfd_luo_preserve()`: prepare serialized state and preserved folios.
  - `memfd_luo_freeze()`: update file position immediately before handover.
  - `memfd_luo_unpreserve()`: undo preservation in the old kernel.
  - `memfd_luo_retrieve()`: restore a new memfd in the new kernel.
  - `memfd_luo_finish()`: cleanup if retrieve was not called.
  - `memfd_luo_can_preserve()`: admits anonymous shmem memfds only.
  - `memfd_luo_get_id()`: uses inode address as the handler-local file identity.
- Preservation helpers:
  - `memfd_luo_preserve_folios()`: pins every folio in the file, preserves each folio, serializes PFN/index/flags, and preserves the serialization array.
  - `memfd_luo_unpreserve_folios()`: unpreserves serialized vmalloc metadata, unpreserves folios, unpins them, and frees metadata.
  - `memfd_luo_retrieve_folios()`: restores preserved folios and adds them to a new shmem mapping.
  - `memfd_luo_discard_folios()`: drops preserved folios when no restore should retain them.
- Serialized ABI/data:
  - `struct memfd_luo_ser`: main preserved record, containing file position, size, seals, folio count, and KHO vmalloc descriptor.
  - `struct memfd_luo_folio_ser`: per-folio PFN, page-cache index, and flags.
  - `MEMFD_LUO_ALL_SEALS`: known seal mask accepted by this implementation.
  - `MEMFD_LUO_FOLIO_DIRTY` and `MEMFD_LUO_FOLIO_UPTODATE`: persisted folio state flags.
- Registered objects:
  - `memfd_luo_file_ops`: liveupdate operation table.
  - `memfd_luo_handler`: file handler with compatible string `MEMFD_LUO_FH_COMPATIBLE`.
  - `memfd_luo_init()`: late init registration with liveupdate.

## Control Flow

- Preservation admission:
  - `memfd_luo_can_preserve()` returns true only for `shmem_file(file)` with `!inode->i_nlink`, excluding linked tmpfs files and hugetlb memfds.
- `memfd_luo_preserve()`:
  - Locks the inode and calls `shmem_freeze(inode, true)`.
  - Allocates `struct memfd_luo_ser` in preserved memory.
  - Reads current seals with `memfd_get_seals()` and rejects unknown bits using `MEMFD_LUO_ALL_SEALS`.
  - Stores file position, inode size, and seals.
  - Refuses files whose page count would exceed the `memfd_pin_folios()` `UINT_MAX` limit.
  - Calls `memfd_luo_preserve_folios()` to pin and preserve all folios.
  - Unlocks and returns serialized physical address plus private pointer to the vmalloc serialization array.
- `memfd_luo_preserve_folios()`:
  - For zero-size files, returns no folio metadata.
  - Allocates a temporary folio pointer array sized by rounded file size.
  - Calls `memfd_pin_folios(file, 0, size - 1, ...)`; this pulls swapped folios into memory and allocates folios for holes.
  - Allocates `struct memfd_luo_folio_ser` entries with `vcalloc()`.
  - For each folio, calls `kho_preserve_folio()`, locks it, marks it dirty, zeroes and marks it uptodate if needed, unlocks it, and records PFN/index/flags.
  - Preserves the metadata array using `kho_preserve_vmalloc()`.
  - On error, unpreserves prior folios, frees metadata, unpins pinned folios, and frees the temporary array.
- Freeze/unpreserve in the old kernel:
  - `memfd_luo_freeze()` updates only `ser->pos`; comments state all other preserved properties remain stable after prepare.
  - `memfd_luo_unpreserve()` locks the inode, unfreezes shmem, unpreserves folios and metadata, frees the main serialized record, and unlocks.
- Restore:
  - `memfd_luo_retrieve()` maps serialized data, validates seal compatibility, allocates a new memfd with `memfd_alloc_file("", MFD_ALLOW_SEALING)`, reapplies seals with `memfd_add_seals()`, restores file position and size, restores the folio metadata array, calls `memfd_luo_retrieve_folios()`, and returns the new file through `args->file`.
  - `memfd_luo_retrieve_folios()` restores each preserved folio from PFN, marks it locked and swapbacked, charges it with `mem_cgroup_charge()`, inserts it with `shmem_add_to_page_cache()`, reapplies uptodate/dirty flags, accounts inode blocks, adds it to the LRU, unlocks, and drops the restore reference.
  - On restore failure, already-added folios remain owned by the file that will be put; not-yet-added folios are restored and put manually.
- Finish/discard:
  - `memfd_luo_finish()` is a safety cleanup for cases where retrieve was not called. It restores vmalloc metadata if present, discards each preserved folio with `kho_restore_folio()` plus `folio_put()`, frees metadata, and frees the main serialized record.
- Registration:
  - `memfd_luo_init()` calls `liveupdate_register_file_handler()`. `-EOPNOTSUPP` is treated as non-fatal; other errors are logged and returned.

## Dependencies

- Live update/KHO infrastructure: `liveupdate_register_file_handler()`, `struct liveupdate_file_op_args`, `kho_alloc_preserve()`, `kho_unpreserve_free()`, `kho_preserve_folio()`, `kho_restore_folio()`, `kho_preserve_vmalloc()`, `kho_restore_vmalloc()`.
- Memfd APIs from `memfd.c`: `memfd_get_seals()`, `memfd_alloc_file()`, `memfd_add_seals()`, and `memfd_pin_folios()`.
- Shmem internals: `shmem_file()`, `shmem_freeze()`, `shmem_add_to_page_cache()`, `shmem_inode_acct_blocks()`, `shmem_recalc_inode()`.
- Memory management: folio locking, dirty/uptodate state, PFN conversion, LRU insertion, cache flushing, vmalloc/vfree, `unpin_folios()`.
- Memcg: `mem_cgroup_charge()` charges restored folios before insertion.
- UAPI/ABI headers: `linux/kho/abi/memfd.h`, `linux/memfd.h`, `uapi/linux/memfd.h`.

## Integration Points

- The liveupdate file handler registry calls the ops in `memfd_luo_file_ops`.
- The KHO handover ABI consumes the physical address stored in `args->serialized_data` and vmalloc metadata descriptors in `struct memfd_luo_ser`.
- Restored files are normal memfds created through `memfd_alloc_file()`, so they integrate with the same shmem, sealing, LSM, and VFS behavior as `memfd_create()`.
- Restore interacts with memory accounting by charging each restored folio before adding it to the page cache.
- Old-kernel cleanup uses `args->private_data` to find the non-preserved vmalloc pointer for folio serialization metadata.

## Risks

- The implementation intentionally materializes sparse holes by pinning every index in the file; large sparse memfds can consume substantial memory during preservation.
- All preserved folios are marked dirty to prevent post-restore reclaim from losing data; this trades correctness for higher unreclaimable pressure after live update.
- Non-uptodate folios are zeroed and marked uptodate; this is correct for holes/fallocated pages but can be expensive.
- Error paths span preserved memory, pinned folios, vmalloc arrays, file refs, page-cache insertion, memcg charges, and inode block accounting; leaks or double puts are the primary risk.
- `memfd_luo_freeze()` only updates file position. Any property that can still change after `preserve()` must either be frozen by `shmem_freeze()`/inode locking assumptions or explicitly handled.
- `memfd_luo_get_id()` uses the inode pointer as an ID, which is suitable only within the old kernel's handler matching lifetime.
- Seal restore depends on `MFD_ALLOW_SEALING`; unsupported future seal bits correctly fail with `-EOPNOTSUPP`.
- `memfd_luo_retrieve_folios()` adds folios before inode block accounting; failure cleanup removes the current folio but leaves already-added folios to file teardown.

## Test/Build Signals

- Build signals:
  - Requires liveupdate/KHO headers and shmem internals; compile with liveupdate enabled and disabled enough to confirm `-EOPNOTSUPP` registration handling.
  - Check ABI compatibility when `struct memfd_luo_ser`, `struct memfd_luo_folio_ser`, or `MEMFD_LUO_ALL_SEALS` changes.
- Runtime signals:
  - Preserve/retrieve zero-size memfd, small dirty memfd, sparse memfd, and fallocated-but-not-uptodate ranges.
  - Verify restored file size, file position, contents, dirty/uptodate behavior, and all supported seals.
  - Verify hugetlb memfds and linked tmpfs files are not admitted by `can_preserve`.
  - Exercise failure injection around folio pinning, `kho_preserve_folio()`, `kho_preserve_vmalloc()`, memcg charge, page-cache insertion, and inode block accounting.
  - Validate cleanup paths: explicit unpreserve in old kernel, successful retrieve, failed retrieve, and finish-without-retrieve.
