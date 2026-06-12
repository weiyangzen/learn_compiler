# Research: sources/linux/fs/nilfs2/mdt.h

## Purpose

`mdt.h` declares the common in-memory support layer for NILFS metadata files. It gives DAT, cpfile, sufile, ifile, and other metadata inodes a shared private state object, common block access helpers, dirty-state helpers, and shadow-map hooks used by checkpointing and garbage collection.

The file is a coordination header rather than an implementation file: it standardizes how metadata-file code reaches `inode->i_private`, serializes metadata updates, locates metadata blocks, and temporarily redirects metadata changes into a shadow page cache.

## Important APIs/Data Structures

- `struct nilfs_shadow_map` stores a shadow bmap copy, a shadow inode/page cache holder, and a list of frozen buffers.
- `struct nilfs_mdt_info` is the common private data for metadata inodes. It contains `mi_sem`, block-group locks, entry layout fields, palloc cache state, optional shadow-map state, and group sizing.
- `NILFS_MDT(inode)` returns the metadata private object from `inode->i_private`.
- `nilfs_is_metadata_file_inode()` tests whether an inode is backed by metadata private state.
- `NILFS_MDT_GFP` defines the default metadata allocation mask with reclaim, I/O, and highmem enabled.
- Block APIs: `nilfs_mdt_get_block()`, `nilfs_mdt_find_block()`, `nilfs_mdt_delete_block()`, `nilfs_mdt_forget_block()`, and `nilfs_mdt_fetch_dirty()`.
- Lifecycle APIs: `nilfs_mdt_init()`, `nilfs_mdt_clear()`, `nilfs_mdt_destroy()`, and `nilfs_mdt_set_entry_size()`.
- Shadow-map APIs: setup, save, restore, clear, freeze-buffer, and lookup-frozen-buffer helpers.
- Dirty helpers: `nilfs_mdt_mark_dirty()` and `nilfs_mdt_clear_dirty()` manipulate the `NILFS_I_DIRTY` bit in the embedded NILFS inode state.
- `nilfs_mdt_cno()` exposes the current checkpoint number from `the_nilfs`.
- `nilfs_mdt_bgl_lock()` returns a block-group spinlock from `mi_bgl`.

## Control Flow

Metadata-file users initialize an inode with `nilfs_mdt_init()`, set per-entry geometry through `nilfs_mdt_set_entry_size()`, then use the block helpers to access logical metadata blocks. When entries are changed, callers mark the metadata inode dirty with `nilfs_mdt_mark_dirty()` so segment construction can pick up pending metadata changes.

Shadow-map flow is declared here for callers that need reversible metadata edits. A caller sets up a `nilfs_shadow_map`, saves the metadata inode state into it, performs changes against redirected buffers, and either restores or clears the shadow state. Frozen-buffer helpers protect buffer contents while bmap/page-cache changes are staged.

## Dependencies

This header includes Linux buffer-head and block-group locking infrastructure plus the listed NILFS headers `nilfs.h` and `page.h`. It depends on `struct nilfs_inode_info` and dynamic inode flags from `nilfs.h`, page/buffer concepts from `page.h`, and `struct the_nilfs` state reachable through `sb->s_fs_info`.

## Integration Points

- `sufile.c` embeds `struct nilfs_mdt_info` as the first member of `struct nilfs_sufile_info` and relies on `mi_sem`, entry sizing, block lookup, and dirty marking.
- `segment.c` uses metadata dirty helpers and shadow-map APIs when collecting metadata, writing checkpoints, and cleaning segments.
- `super.c` destroys metadata private state through `nilfs_mdt_destroy()` when freeing metadata inodes.
- `page.c` supplies buffer operations that metadata block helpers and shadow-map code rely on.

## Risks

- `NILFS_MDT()` assumes `inode->i_private` is initialized with compatible metadata-private storage; misuse on ordinary files would reinterpret unrelated memory.
- Dirty tracking is bit based and separate from VFS inode dirty state, so missing `nilfs_mdt_mark_dirty()` calls can silently omit metadata from segment construction.
- Shadow-map operations are stateful and must be paired correctly; stale frozen buffers or an uncleared shadow map can corrupt later metadata writes.
- Metadata entry geometry drives block and entry indexing in users such as sufile; wrong entry size or first-entry offset can address the wrong on-disk metadata.
- Block-group locks are returned by pointer without validation beyond `mi_bgl`, so initialization order matters.

## Test/Build Signals

- Build success checks that metadata users agree on `struct nilfs_mdt_info` layout and that inline helpers match `struct nilfs_inode_info` and `struct the_nilfs` fields.
- Runtime signals include metadata files becoming dirty after segment-usage changes, clean teardown through `nilfs_mdt_destroy()`, and successful GC paths using shadow-map save/restore.
- Important failure signals are missing header or metadata blocks reported as `-EIO`, dirty metadata not collected into a super-root segment, and lockdep issues around `mi_sem` or block-group locks.
