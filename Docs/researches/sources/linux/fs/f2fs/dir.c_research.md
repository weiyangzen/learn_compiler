# Research: sources/linux/fs/f2fs/dir.c

## Purpose
`dir.c` implements F2FS directory entry lookup, insertion, deletion, metadata initialization, and directory iteration. It handles hashed directory layout, inline versus regular dentry storage, encrypted filenames, Unicode casefolding, parent/child link metadata, empty-directory checks, and `readdir()` integration with VFS file operations.

## Important APIs/Data Structures
- `f2fs_dir_operations`: directory file operations table using `f2fs_readdir()` for `iterate_shared`, plus generic llseek/read-dir, fsync, ioctl, compat ioctl, and lease support.
- `struct f2fs_filename`: packed filename state containing user, disk, encrypted, casefolded, and hash forms used by lookup and creation.
- `struct f2fs_dentry_ptr`: abstract pointer over inline or block-based dentry arrays, bitmap, and filename slots.
- `f2fs_setup_filename()` and `f2fs_prepare_lookup()`: filename preparation entry points around fscrypt and F2FS hashing/casefolding.
- `__f2fs_find_entry()` and `f2fs_find_entry()`: hashed directory lookup entry points.
- `f2fs_add_dentry()`, `f2fs_add_regular_entry()`, and `f2fs_do_add_link()`: dentry insertion paths.
- `f2fs_delete_entry()`, `f2fs_drop_nlink()`, and `f2fs_empty_dir()`: deletion and emptiness logic.
- `f2fs_fill_dentries()` and `f2fs_readdir()`: directory iteration and encrypted-name conversion.

## Control Flow
Lookup starts by preparing a `struct f2fs_filename`. `f2fs_setup_filename()` and `f2fs_prepare_lookup()` call fscrypt helpers, optionally compute a Unicode casefolded name, and compute or recover the F2FS directory hash. `__f2fs_find_entry()` first checks inline dentries, then walks hash levels up to `i_current_depth`. Each level maps the filename hash to a bucket with `dir_block_index()`, reads candidate dentry folios with `f2fs_find_data_folio()`, and scans entries with `f2fs_find_target_dentry()`. Casefolded directories can fall back from hash-filtered lookup to linear lookup depending on the mount lookup mode and compatibility state.

Insertion flows through `f2fs_do_add_link()`. It prepares the filename and may re-check the on-disk directory if the task that created the lookup differs from the current task. `f2fs_add_dentry()` tries inline insertion first and falls back to `f2fs_add_regular_entry()`. The regular path chooses the remembered level from the failed lookup when possible, allocates or reads a dentry folio with `f2fs_get_new_data_folio()`, finds free bitmap slots via `f2fs_room_for_filename()`, initializes child inode metadata through `f2fs_init_inode_metadata()`, writes the dentry with `f2fs_update_dentry()`, marks the dentry folio dirty, and updates parent metadata and directory depth.

New directory inode setup uses `make_empty_dir()` and `f2fs_do_make_empty_dir()` to write `.` and `..`. `f2fs_init_inode_metadata()` creates or loads the inode folio, initializes ACL/security/encryption context for new inodes, copies dentry name metadata into the inode page with `init_dent_inode()`, handles tmpfile/link recovery state, and updates inode link state.

Deletion uses `f2fs_delete_entry()`. It marks update time, records strict-fsync transition state if needed, delegates inline dentry deletion when applicable, otherwise clears bitmap slots in the dentry block, marks the folio dirty, truncates now-empty dentry blocks, clears dirty cache tags for discarded blocks, updates parent metadata, and drops child link counts with orphan handling when an inode is supplied.

Directory iteration uses `f2fs_readdir()`. It prepares fscrypt readdir state for encrypted directories, handles inline dentries separately, performs page-cache readahead over dentry blocks, reads each dentry folio, and calls `f2fs_fill_dentries()` to validate names, convert encrypted disk names to user names, emit entries with `dir_emit()`, and optionally prefetch inode node pages.

## Dependencies
- VFS directory APIs: `struct file_operations`, `dir_context`, `dir_emit()`, generic directory read/llseek helpers, inode link and timestamp updates.
- F2FS data I/O helpers from `data.c`: `f2fs_find_data_folio()`, `f2fs_get_new_data_folio()`, `f2fs_clear_page_cache_dirty_tag()`, and dentry-block folio writeback waits.
- F2FS inline directory helpers, inode metadata helpers, ACL/security/xattr setup, orphan handling, fsync transition tracking, and inode dirty marking.
- fscrypt APIs for lookup preparation, no-key names, encrypted-name matching, and readdir name conversion.
- Unicode casefold support when enabled, including `utf8_casefold()` and `generic_ci_match()`.

## Integration Points
- Name lookup, create, link, tmpfile, unlink, rmdir, and rename paths call the exported directory helpers to find or mutate dentries.
- Parent inode metadata is synchronized with directory depth and link-count changes through `f2fs_update_parent_metadata()`.
- Roll-forward recovery depends on `init_dent_inode()` storing name and hash information in inode pages, especially for encrypted and casefolded names.
- Directory storage integrates with inline dentry code for small directories and with data-page allocation for regular dentry blocks.
- Readdir integrates with node readahead through `f2fs_ra_node_page()` when enabled.

## Risks
- Filename handling combines encryption, no-key lookup, Unicode casefolding, and hash fallback. A mismatch in prepared filename state can cause false negatives, duplicate entries, or compatibility regressions.
- Dentry bitmap and slot accounting must remain consistent with variable-length names. Corrupt `name_len` handling can overrun dentry arrays or force fsck-needed state.
- The create race mitigation relies on `F2FS_I(dir)->task`; incorrect assumptions can miss duplicate on-disk dentries from stackable filesystem behavior.
- Directory depth growth can fail at `MAX_DIR_HASH_DEPTH`; fault injection also targets this path.
- Deleting an empty dentry block also truncates a hole and manipulates page-cache dirty tags, so folio state and dirty-page accounting must stay synchronized.
- Inline and regular dentry paths must preserve equivalent metadata and locking behavior.

## Test/Build Signals
- Build coverage should include encrypted names, Unicode/casefold support, compat ioctl, and inline directory support.
- Lookup tests should cover hash lookup, casefold fallback, no-key encrypted names, dot/dotdot, and large hash-depth directories.
- Mutation tests should cover create, link, tmpfile, mkdir, unlink, rmdir, rename-related link count updates, ENOSPC at depth limits, and conversion from inline to regular dentries.
- Readdir tests should cover encrypted directories, corrupted or zero `name_len` detection, interruptible iteration, page-cache readahead, and stable `ctx->pos` progression.
- Fsck-needed warnings and tracepoints around readdir provide runtime signals for corrupted dentry handling.
