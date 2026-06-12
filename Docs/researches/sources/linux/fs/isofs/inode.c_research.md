# Research: sources/linux/fs/isofs/inode.c

## Purpose
This is the central ISO9660 filesystem implementation file. It handles module registration, mount option parsing, superblock discovery, root inode selection, inode allocation/read, block mapping, statfs, and address-space operations for normal files.

## Important APIs and Data Structures
Important structures are `struct isofs_options`, `struct isofs_sb_info`, `struct iso_inode_info`, `isofs_sops`, `isofs_dentry_ops`, `isofs_aops`, and `iso9660_fs_type`. Key APIs include `isofs_parse_param`, `isofs_fill_super`, `isofs_get_blocks`, `isofs_bread`, `__isofs_iget`, `isofs_init_fs_context`, `init_iso9660_fs`, and `exit_iso9660_fs`.

## Control Flow
Mount setup allocates options with defaults, parses parameters, and calls `get_tree_bdev`. `isofs_fill_super` allocates superblock info, chooses block size, locates the requested or last CD session, scans volume descriptors, detects ISO, High Sierra, and Joliet descriptors, enforces read-only mounting, sets filesystem limits, loads NLS if needed, initializes Rock Ridge/Joliet options, reads the root inode, and chooses Rock Ridge over Joliet unless disabled or broken-media heuristics require switching. Inode lookup uses `iget5_locked` keyed by block/offset, then `isofs_read_inode` parses the directory record, applies ISO defaults, optional Rock Ridge overrides, permissions, format flags, and operation vectors. Block mapping walks multi-extent Level 3 sections when needed.

## Dependencies
Dependencies include block-device superblock mounting, buffer-head I/O, CD-ROM session APIs, NLS, fs context parsing, mpage read helpers, Rock Ridge parsing, Joliet conversion, zisofs address-space operations, and VFS inode/dentry/superblock APIs.

## Integration Points
All other isofs files plug into this file: `dir.c` supplies directory ops, `namei.c` lookup, `export.c` export ops, `rock.c` inode/name/symlink metadata, `joliet.c` Unicode names, `compress.c` compressed file reads, and `util.c` ISO date conversion.

## Risks
The mount path handles many legacy and malformed media variants, so descriptor validation, block-size selection, and Rock Ridge/Joliet fallback are high-risk. Multi-extent files cap scanning at 100 sections. Read-only enforcement is critical. Block mapping must not allocate and must avoid mapping beyond EOF except tolerated page-cache tail reads.

## Test and Build Signals
Signals include successful module init/exit, mounting plain ISO, High Sierra, Joliet, Rock Ridge, multisession, Level 3 multi-extent, zisofs, and corrupt-media images. Tests should cover mount options for `uid`, `gid`, `mode`, `dmode`, `map`, `check`, `session`, `sbsector`, `hide`, `showassoc`, `norock`, `nojoliet`, and `nocompress`.
