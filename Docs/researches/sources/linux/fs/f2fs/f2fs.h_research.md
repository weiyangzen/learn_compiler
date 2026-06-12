# Research: sources/linux/fs/f2fs/f2fs.h

## Purpose

`f2fs.h` is the central private header for the Linux F2FS filesystem implementation. It defines the shared in-memory model for a mounted F2FS instance, its inodes, node manager, segment manager, checkpoint/discard/flush controllers, extent caches, compression contexts, IO descriptors, statistics, mount options, and feature predicates. It also declares the cross-file APIs implemented by `file.c`, `inode.c`, `dir.c`, `node.c`, `segment.c`, `checkpoint.c`, `data.c`, `gc.c`, `recovery.c`, `debug.c`, `inline.c`, `shrinker.c`, `extent_cache.c`, `sysfs.c`, `compress.c`, and related optional modules.

The header is not a narrow interface layer; it is the internal contract that lets the F2FS implementation share layout constants, locking wrappers, accounting helpers, fault injection hooks, and compile-time feature fallbacks across all major filesystem paths.

## Important APIs/Data Structures

The core mounted-filesystem state is `struct f2fs_sb_info`. It wraps the VFS `super_block`, raw superblock and checkpoint blocks, feature and mount state, node/segment managers, merged write bios, checkpoint locks, inode tracking lists, extent cache roots, valid block/node/inode counters, GC state, sysfs kobjects, shrinker membership, multi-device metadata, error tracking, optional statistics, optional compression cache state, and optional IO statistics. Most inline helpers take or derive an `f2fs_sb_info` through `F2FS_SB()`, `F2FS_I_SB()`, `F2FS_M_SB()`, or `F2FS_F_SB()`.

`struct f2fs_inode_info` is F2FS's private inode extension around `struct inode`. It stores on-disk flags, advisory bits, directory depth or GC failure count, parent inode number, dirty page count, per-inode semaphores, extent tree pointers, COW/atomic inode linkage, inline-xattr metadata, project quota, creation/disk times, compression parameters, atomic write accounting, and optional fscrypt state.

Mount and feature surfaces are represented by `enum f2fs_mount_opt`, `struct f2fs_mount_info`, `F2FS_FEATURE_*` bits, and generated helpers such as `f2fs_sb_has_encrypt()`, `f2fs_sb_has_blkzoned()`, `f2fs_sb_has_compression()`, and `f2fs_sb_has_packed_ssa()`. The option macros `set_opt()`, `clear_opt()`, and `test_opt()` operate on `sbi->mount_opt.opt`.

Checkpoint and recovery support includes `struct cp_control`, `struct cp_stats`, `struct ckpt_req`, `struct ckpt_req_control`, checkpoint reason bits such as `CP_UMOUNT`, `CP_SYNC`, `CP_RECOVERY`, and helpers including `set_ckpt_flags()`, `clear_ckpt_flags()`, `__get_cp_reason()`, `enabled_nat_bits()`, and checkpoint pack address helpers. `struct ino_entry`, `struct inode_entry`, `struct fsync_node_entry`, and `struct fsync_inode_entry` define the list entries used for orphan, fsync, append/update, and recovery bookkeeping.

Discard and flush support is represented by `struct discard_info`, `struct discard_cmd`, `struct discard_policy`, `struct discard_cmd_control`, `struct flush_cmd`, and `struct flush_cmd_control`. Merge predicates such as `__is_discard_back_mergeable()` and `__is_discard_front_mergeable()` enforce logical contiguity and maximum request size.

Node and segment management use `struct f2fs_nm_info` for NAT/free-NID state and `struct f2fs_sm_info` for SIT/free/dirty/curseg state. `struct dnode_of_data` carries the state needed to locate or allocate a data block through an inode node path. Log types such as `CURSEG_HOT_DATA`, `CURSEG_WARM_NODE`, and `CURSEG_COLD_DATA_PINNED` encode F2FS's hot/warm/cold data and node allocation classes.

Directory and filename handling is built around `struct f2fs_filename` and `struct f2fs_dentry_ptr`. `make_dentry_ptr_block()` and `make_dentry_ptr_inline()` normalize regular dentry blocks and inline dentry storage into a common bitmap/dentry/filename view.

Extent caching is modeled by `enum extent_type`, `struct extent_info`, `struct extent_node`, `struct extent_tree`, and `struct extent_tree_info`. Read extents store logical file offset, physical block address, length, and optionally compressed physical length; age extents store block age and allocation counters. Inline conversions `get_read_extent_info()` and `set_raw_read_extent()` translate between in-memory and on-disk read extent forms.

IO is described by `enum page_type`, `enum temp_type`, `enum iostat_type`, `struct f2fs_io_info`, `struct f2fs_bio_info`, and `struct f2fs_map_blocks`. The map structure is the common result container for logical-to-physical block translation, including DIO and multi-device details.

Compression state is defined by `enum compress_algorithm_type`, `struct compress_data`, `struct compress_ctx`, `struct compress_io_ctx`, and `struct decompress_io_ctx`. Optional compression APIs are declared under `CONFIG_F2FS_FS_COMPRESSION`, with stubs that warn or return unsupported values when compression is disabled.

Locking and state helpers include `struct f2fs_rwsem`, `f2fs_down_read()`, `f2fs_down_write()`, traced lock APIs, SBI flag helpers, inode flag helpers, folio private-bit helpers, valid block/node/inode accounting helpers, allocation wrappers with fault injection, quota predicates, discard capability predicates, and read-only checks.

## Control Flow

Most runtime control flow enters implementation files through VFS operations, then uses this header's inline helpers and structures to move between high-level operations and F2FS-specific state. For example, file writes and truncation flow through declared `file.c` and `data.c` APIs, then use `f2fs_map_blocks`, `dnode_of_data`, block accounting helpers, checkpoint locks, and segment allocation declarations from this header.

Mount-time control builds `f2fs_sb_info`, parses `f2fs_mount_info`, loads raw superblock/checkpoint state, initializes node and segment managers, write-merge IO structures, checkpoint request control, discard/flush controllers, GC, extent caches, sysfs, shrinker state, and optional compression/stat/iostat fields. The header encodes the cross-module layout that those initialization routines fill.

Block allocation control is guarded by quota and global accounting. `inc_valid_block_count()` reserves quota, optionally injects `FAULT_BLOCK`, increments `alloc_valid_block_count` before changing global counters, compares against `get_available_block_count()`, handles partial allocation if allowed, then updates inode block count. `dec_valid_block_count()` performs the inverse and marks `SBI_NEED_FSCK` if global or inode counters are inconsistent.

Node allocation accounting follows a similar path in `inc_valid_node_count()` and `dec_valid_node_count()`: inode quota or block quota is reserved, free block and free node capacity are checked, global valid node/block counters are updated under `stat_lock`, and inode dirtiness or i_blocks state is updated.

Checkpoint control uses checkpoint flags protected by `sbi->cp_lock`, checkpoint pack address helpers, checkpoint reason selection, NAT/SIT bitmap pointers, and queued checkpoint requests. Operations that need checkpoint exclusion use `cp_global_sem`, `cp_rwsem`, `node_write`, `node_change`, and the declared `f2fs_lock_op()`/`f2fs_unlock_op()` APIs.

IO control aggregates writes by page type through `f2fs_bio_info` and `f2fs_io_info`. Helper predicates classify DATA/NODE/META IO, track in-flight IO via `nr_pages`, and let background GC/discard decide idleness through `is_idle()`. `f2fs_handle_page_eio()` escalates repeated read EIOs on the same folio offset into checkpoint stop reasons after `MAX_RETRY_PAGE_EIO`.

Inline inode state transitions are bit-driven. `get_inline_info()` imports raw inode inline flags into `f2fs_inode_info::flags`; `set_raw_inline()` writes private flags back to the raw inode. Setting or clearing selected inode flags calls `__mark_inode_dirty_flag()`, which decides when a metadata update must be journaled or made recoverable.

Compression control is enabled by `set_compress_context()`, which copies mount compression options into `f2fs_inode_info`, marks the file compressed, updates stats, and dirties the inode. `f2fs_disable_compressed_file()` takes `i_sem`, rejects files that are mmaped, under writeback, or already have blocks, then clears compression state and statistics.

## Dependencies

This header depends heavily on Linux kernel facilities: VFS inode/superblock/address-space types, folios/pages, radix trees, red-black trees, lists, atomics, percpu counters, wait queues, completions, rw semaphores, spinlocks, mutexes, workqueues, block devices, bios, quota, fscrypt, fsverity, CRC32, kobjects, task scheduling, and memory allocation APIs.

It also depends on F2FS on-disk format definitions such as `struct f2fs_super_block`, `struct f2fs_checkpoint`, `struct f2fs_node`, `struct f2fs_inode`, `struct f2fs_summary_block`, NAT/SIT journal entries, inline flags, checkpoint flags, block address sentinels, segment constants, and error/stop-reason constants. Those are expected to come from the surrounding F2FS include chain and generated kernel configuration.

Compile-time feature dependencies are extensive. `CONFIG_F2FS_FAULT_INJECTION`, `CONFIG_F2FS_CHECK_FS`, `CONFIG_F2FS_UNFAIR_RWSEM`, `CONFIG_QUOTA`, `CONFIG_FS_ENCRYPTION`, `CONFIG_UNICODE`, `CONFIG_BLK_DEV_ZONED`, `CONFIG_F2FS_STAT_FS`, `CONFIG_F2FS_FS_COMPRESSION`, `CONFIG_F2FS_IOSTAT`, `CONFIG_DEBUG_LOCK_ALLOC`, scheduler stats, delay accounting, and 64-bit support all change available fields or helper behavior.

Local build metadata shows `f2fs.h` supports the `f2fs.o` module built when `CONFIG_F2FS_FS` is enabled. The local `Makefile` includes the core objects `dir.o`, `file.o`, `inode.o`, `namei.o`, `hash.o`, `super.o`, `inline.o`, `checkpoint.o`, `gc.o`, `data.o`, `node.o`, `segment.o`, `recovery.o`, `shrinker.o`, `extent_cache.o`, and `sysfs.o`, with optional `debug.o`, `xattr.o`, `acl.o`, `verity.o`, `compress.o`, and `iostat.o`.

## Integration Points

The header is the integration point between F2FS and the VFS. It declares the external operation tables `f2fs_dir_operations`, `f2fs_file_operations`, inode operation tables, and address-space operation tables for data, node, and meta mappings. `F2FS_I()`, `F2FS_SB()`, and related helpers bridge generic VFS objects to F2FS-private state.

It integrates with block IO through `f2fs_io_info`, merged bio state, discard and flush command controllers, writeback counters, block device capability helpers, zoned-device helpers, and multi-device mapping helpers such as `f2fs_target_device()` and `f2fs_target_device_index()`.

It integrates with checkpoint/recovery by declaring checkpoint APIs, orphan inode APIs, dirty inode APIs, fsync node tracking, roll-forward recovery entry points, NAT/SIT summary restoration, metadata page access, and checkpoint request threading.

It integrates with node and segment allocation by exposing NAT/free-NID management, curseg/log type constants, segment allocation APIs, victim selection, SSR/GC predicates, discard trim APIs, and data block replacement/update APIs.

It integrates optional kernel services through conditional wrappers: fscrypt and encrypted filename handling, fsverity post-read processing, Unicode casefold lookup, quota file detection and accounting, debugfs/stat accounting, sysfs registration, shrinkers, zoned block devices, fault injection, and compression backends.

## Risks

Many helpers mutate global counters, inode counters, quota reservations, and dirty/recovery flags inline. A caller that bypasses these helpers or calls them with the wrong lock/quota pairing can create silent accounting drift that later becomes `SBI_NEED_FSCK`, ENOSPC misbehavior, or quota leakage.

The header encodes several on-disk ABI assumptions. `block_t` and `nid_t` remain `u32`; feature bits, checkpoint flags, inline flag bits, compression headers, inode flags, and NAT/SIT bitmap layout must stay compatible with existing filesystems. Changing constants or structure interpretation can corrupt mount, recovery, or fsck behavior.

Conditional compilation changes structure layout and behavior. Code that assumes compression, iostat, stats, quotas, encryption, Unicode, zoned storage, or unfair rwsems are always present will break in other kernel configurations. The stub functions intentionally return conservative values or warnings, so callers must handle disabled features.

Concurrency risk is high because the header exposes many lock families: checkpoint locks, inode semaphores, GC semaphores, IO rwsems, spinlocks for counters/lists, mutexes for flush/writepage/shrinker paths, and optional traced lock contexts. Lock-order changes can deadlock checkpoint, writeback, GC, and recovery paths.

Folio private data helpers multiplex bit flags and shifted private data in `folio->private`. Misinterpreting pointer versus non-pointer layout, forgetting to detach when only the marker bit remains, or mixing generic page-private users with F2FS private bits can leak references or corrupt page state.

Discard and zoned-device helpers depend on logical block ranges, device indices, and zone bitmaps. Off-by-one errors in multi-device block translation or sequential-zone detection can issue writes/discards to invalid regions or violate zoned write constraints.

Fault injection hooks deliberately alter allocation, block reservation, page get, IO, lock, and checkpoint behavior. Production paths must not assume wrappers such as `f2fs_kmalloc()`, `f2fs_filemap_get_folio()`, or accounting helpers fail only under ordinary memory pressure.

## Test/Build Signals

A basic build signal is compiling the F2FS filesystem with `CONFIG_F2FS_FS=y` or `m`, because this header is included by nearly every F2FS object. The local `Kconfig` shows dependencies on `BLOCK`, `BUFFER_HEAD`, `NLS`, `CRC32`, and `FS_IOMAP`, plus optional selections for encryption algorithms and compression backends.

Important configuration matrix signals include builds with and without `CONFIG_F2FS_STAT_FS`, `CONFIG_F2FS_FS_XATTR`, `CONFIG_F2FS_FS_POSIX_ACL`, `CONFIG_FS_VERITY`, `CONFIG_F2FS_FS_COMPRESSION`, `CONFIG_F2FS_IOSTAT`, `CONFIG_F2FS_FAULT_INJECTION`, `CONFIG_F2FS_CHECK_FS`, `CONFIG_F2FS_UNFAIR_RWSEM`, `CONFIG_QUOTA`, `CONFIG_UNICODE`, and `CONFIG_BLK_DEV_ZONED`. These configurations exercise the header's conditional fields, stubs, and inline branches.

Runtime filesystem signals should cover mount/unmount, checkpoint and roll-forward recovery, orphan recovery, file create/write/truncate/fsync, directory lookup and inline dentry conversion, quota accounting, discard/fstrim, GC, read and age extent cache behavior, compression enable/disable and compressed read/write, encrypted and verity files, multi-device direct IO, and zoned-device allocation if supported.

Fault-injection testing is especially relevant because this header wires `time_to_inject()` into allocation, page acquisition, block reservation, and other critical paths. Useful signals include expected ENOMEM/ENOSPC handling, no leaked quota reservations, no unbalanced valid block/node counters, no stuck checkpoint/discard/flush requests, and no unexpected `SBI_NEED_FSCK` except for intentional consistency detections.

Static build warnings around this file are meaningful because many functions are `static inline` and type/field mismatches appear only in the translation units that use them. Sparse, lockdep-enabled kernels, KASAN/KCSAN, and debug configurations can expose misuse of endian conversions, lock ordering, folio private state, and conditional fields.
