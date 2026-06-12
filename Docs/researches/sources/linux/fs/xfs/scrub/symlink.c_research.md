# Research: sources/linux/fs/xfs/scrub/symlink.c

## Purpose
This file scrubs symbolic link contents. It verifies that the target inode is a symlink, checks target length and representation, reads remote symlink blocks when needed, and marks the symlink data fork corrupt or healthy.

## Important APIs/data structures
`xchk_setup_symlink` allocates a `XFS_SYMLINK_MAXLEN + 1` buffer for target reads and, when repair is possible, calls `xrep_setup_symlink` to reserve repair resources. `xchk_symlink` performs the actual validation using `struct xfs_inode`, `struct xfs_ifork`, `xfs_symlink_remote_read`, and scrub health helpers such as `xchk_file_looks_zapped`, `xchk_fblock_set_corrupt`, and `xchk_mark_healthy_if_clean`.

## Control flow
Setup allocates the buffer before acquiring inode locks and then delegates to `xchk_setup_inode_contents`. Scrub rejects non-symlinks with `-ENOENT`, treats a zapped symlink flag as corrupt, checks `i_disk_size` for positive and maximum length bounds, validates inline targets against fork size and `strnlen`, and reads remote targets into `sc->buf` to ensure a NUL occurs no earlier than the recorded length.

## Dependencies
The scrubber depends on XFS symlink constants and helpers, remote symlink block reading, inode fork layout, health flag definitions, and the repair setup function declared elsewhere. It uses `XCHK_GFP_FLAGS` from `scrub.h` for recoverable allocation behavior.

## Integration points
`scrub.c` wires this file into `XFS_SCRUB_TYPE_SYMLINK` with `xchk_setup_symlink`, `xchk_symlink`, and `xrep_symlink`. The buffer allocated here is reused by symlink repair for salvage and rebuild staging.

## Risks
The target on disk is not necessarily NUL-terminated, so all string checks must be bounded. Inline and remote symlinks have different failure modes: bad fork sizes, missing remote blocks, verifier failures, and stale zapped health flags. A read error must be processed through `xchk_fblock_process_error` so scrub output flags reflect metadata status correctly.

## Test/build signals
Useful tests include inline symlink, remote symlink, zero/oversized `i_disk_size`, missing NUL within bounds, and zapped symlink cases. Runtime signals are data-fork corruption flags and clearing `XFS_SICK_INO_SYMLINK_ZAPPED` after a clean remote symlink.
