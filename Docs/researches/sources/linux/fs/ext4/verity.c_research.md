# Research: sources/linux/fs/ext4/verity.c

## Purpose

`verity.c` implements `fsverity_operations` for ext4. Ext4 stores fs-verity metadata beyond the file's visible `i_size`, beginning at the next 64 KiB boundary. The file remains read-only to userspace while ext4 internally reads and writes Merkle tree blocks and the fs-verity descriptor through pagecache operations that can address data beyond EOF.

## Important APIs/Data Structures

- `ext4_verity_metadata_pos()` computes the hidden metadata start as `round_up(inode->i_size, 65536)`.
- `pagecache_read()` reads bytes from `inode->i_mapping` beyond `i_size` using `read_mapping_folio()` and `memcpy_from_file_folio()`.
- `pagecache_write()` writes bytes beyond `i_size` through the mapping's `write_begin`/`write_end` address-space operations.
- `ext4_begin_enable_verity()` prepares an inode for enabling verity: rejects DAX, rejects concurrent verity enable, attaches the jbd2 inode, initializes quotas, converts inline data, requires extents, truncates stray post-EOF blocks, and adds the inode to the orphan list while marking `EXT4_STATE_VERITY_IN_PROGRESS`.
- `ext4_end_enable_verity()` writes the descriptor, flushes data and metadata, marks the inode with `EXT4_INODE_VERITY`, removes the orphan entry, and clears in-progress state; on failure it truncates hidden metadata and cleans up state.
- `ext4_write_verity_descriptor()` stores the descriptor after the Merkle tree and writes the descriptor size in the last four bytes of the last allocated filesystem block.
- `ext4_get_verity_descriptor_location()` finds the last extent, reads the size trailer, validates descriptor bounds, and returns descriptor position and size.
- `ext4_get_verity_descriptor()`, `ext4_read_merkle_tree_page()`, `ext4_readahead_merkle_tree()`, and `ext4_write_merkle_tree_block()` implement the fs-verity operation table callbacks.
- `ext4_verityops` is the exported `struct fsverity_operations`.

## Control Flow

Enabling verity starts with `ext4_begin_enable_verity()`. It rejects DAX inodes, refuses duplicate in-progress operations, initializes journaling/quota state that would normally be initialized on write-open, evicts inline data, requires extent-based files, truncates unrelated post-EOF blocks, starts a small journal transaction, adds the inode to the orphan list, and sets the in-memory verity-in-progress state.

The fs-verity layer writes Merkle tree blocks by calling `ext4_write_merkle_tree_block()`, which offsets the fs-verity position by `ext4_verity_metadata_pos()` and writes through `pagecache_write()`.

Completion enters `ext4_end_enable_verity()`. If fs-verity passes a descriptor, ext4 appends it with `ext4_write_verity_descriptor()`, waits for all pagecache writes, starts a transaction, marks fast commit ineligible for this operation, removes the orphan entry, reserves inode write access, sets `EXT4_INODE_VERITY`, persists the inode, stops the journal transaction, and clears in-progress state. If any step fails, or if fs-verity passes `desc == NULL`, cleanup truncates pagecache and disk blocks back to `i_size`, removes any orphan entry, clears in-progress state, and returns the error.

Reading verity metadata later uses `ext4_get_verity_descriptor_location()` to locate the final allocated extent, derive the descriptor-size trailer location, read and validate the size, round the descriptor start down to a filesystem block boundary, and ensure it is still inside ext4's hidden verity metadata region. Merkle tree reads and readahead offset page indexes by the hidden metadata start and then use generic fs-verity helpers.

## Dependencies

This file depends on quota initialization, ext4 extent lookup, ext4 journaling, orphan handling, inline-data conversion, pagecache folio APIs, generic fs-verity Merkle tree helpers, and inode flag/state helpers from `ext4.h`, `ext4_extents.h`, and `ext4_jbd2.h`.

The implementation assumes verity files are extent-based and not DAX. It relies on ext4 encryption semantics because hidden verity metadata must be encrypted with file contents when the file is encrypted; storing the descriptor in xattrs is intentionally avoided.

## Integration Points

- `super.c` installs `sb->s_vop = &ext4_verityops` when `CONFIG_FS_VERITY` is enabled.
- fs-verity calls `begin_enable_verity`, `write_merkle_tree_block`, `end_enable_verity`, `get_verity_descriptor`, `read_merkle_tree_page`, and `readahead_merkle_tree`.
- Ext4 orphan handling protects partially enabled verity files across crashes.
- JBD2 transactions persist orphan-list changes and the final verity inode flag.
- Extent lookup via `ext4_find_extent()` is used to locate the descriptor-size trailer in the last allocated block.
- Pagecache writeback via `filemap_write_and_wait()` is a crash-consistency boundary before the inode verity flag is made durable.

## Risks

- Hidden metadata lives beyond `i_size`, so generic file read/write helpers cannot be used blindly. Pagecache operations must preserve the in-progress state until writes beyond EOF are flushed.
- Descriptor location depends on the last allocated extent. Any unrelated post-EOF blocks would confuse lookup, which is why begin-enable truncates them first.
- Crash consistency depends on the orphan list and ordering: write metadata, flush it, then persist `EXT4_INODE_VERITY` and remove the orphan entry in a transaction.
- DAX and inline-data interactions are explicitly rejected or converted. Allowing them without new support would bypass assumptions in pagecache and metadata storage.
- Bounds checks around descriptor size and position protect against corrupted files. Incorrect rounding or validation could read attacker-controlled blocks as descriptors.
- Fast commit is marked ineligible for verity completion; missing that would risk replay lacking the full operation semantics.

## Test/Build Signals

- Build coverage requires `CONFIG_FS_VERITY` and should also cover encryption, quota, bigalloc/blocksize variants, and extent-only behavior.
- Functional tests should enable verity on normal files, encrypted files, sparse files, and files whose size is near a 64 KiB boundary.
- Negative tests should cover DAX files, inline-data conversion failure, non-extent files, concurrent enable attempts, writeback failure, orphan cleanup after interrupted enable, and corrupted descriptor trailers.
- Read tests should verify descriptor retrieval with zero-size query, too-small buffer returning `-ERANGE`, Merkle tree page reads, and readahead offsets.
- Crash/recovery tests should confirm that partially written verity metadata beyond EOF is truncated unless the verity inode flag was successfully persisted.
