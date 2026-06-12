# Research: sources/linux/fs/ubifs/ubifs.h

## Purpose
`ubifs.h` is the central in-kernel UBIFS interface and state definition. It includes the media format header, imports kernel/VFS/UBI/crypto interfaces, defines in-memory structures, enumerates internal states, and declares the cross-file functions that bind UBIFS I/O, journal, TNC, LPT, budgeting, xattr, recovery, encryption, compression, and sysfs code together.

## Important APIs/Data Structures
- Core constants: `UBIFS_SUPER_MAGIC`, `MIN_INDEX_LEBS`, `MIN_WRITE_SZ`, inode and sequence-number watermarks, journal head aliases, xattr accounting macros, and znode age limits.
- In-memory inode: `struct ubifs_inode` wraps `struct inode` and tracks UBIFS-specific xattr counts, dirty state, compression flags, `ui_mutex`, `xattr_sem`, size shadows, bulk-read state, inline data, and fscrypt info.
- Core mount state: `struct ubifs_info` is the primary filesystem object containing superblock/master state, journal heads, commit locks, TNC root and buffers, LPT geometry and heaps, budgeting statistics, UBI geometry, orphan state, GC state, authentication state, mount options, and debug/sysfs state.
- Tree and allocation structures: `ubifs_znode`, `ubifs_zbranch`, `ubifs_lprops`, `ubifs_pnode`, `ubifs_nnode`, `ubifs_wbuf`, `ubifs_bud`, `ubifs_jhead`, `ubifs_budget_req`, and orphan/scan helper structures.
- Function declarations expose module boundaries: I/O, scan, log, journal, budgeting, TNC, commit, master, superblock, replay, GC, orphan, LPT, lprops, file, dir, xattr, recovery, ioctl, compression, sysfs, and crypto.

## Control Flow
The header itself is declarative, but it documents UBIFS control flow through shared state and APIs. Mount initializes `ubifs_info`, reads superblock/master nodes, initializes LPT/TNC, replays the journal, and starts background commit/GC infrastructure. VFS operations enter through declared file/dir/xattr/ioctl functions, reserve budget, update in-memory inode state under `ui_mutex` or `xattr_sem`, journal node changes, and eventually commit TNC/LPT/orphan state. Write paths use write buffers and journal heads; recovery and replay paths use scan structures to rebuild or validate state.

## Dependencies
This header depends on Linux VFS types, UBI interfaces, synchronization primitives, page cache APIs, xattr/security/fscrypt support, crypto hash APIs, and UBIFS local media, debug, misc, and key helpers. Conditional compilation gates encryption, authentication, xattr, security, and compat ioctl interfaces.

## Integration Points
- `xattr.c` consumes the xattr prototypes, `struct ubifs_inode`, `struct ubifs_budget_req`, journal declarations, TNC lookup helpers, and media constants.
- All UBIFS implementation files share `struct ubifs_info`; changes to its fields affect mount, commit, GC, LPT, recovery, and sysfs code.
- VFS exports include `ubifs_file_operations`, `ubifs_dir_operations`, inode operations, super operations, xattr handlers, fscrypt operations, and sysfs registration helpers.
- UBI integration is represented by LEB read/write/unmap/map APIs and UBI volume/device info stored in `ubifs_info`.

## Risks
- Locking contracts are embedded in the structures: `ui_mutex`, `xattr_sem`, `tnc_mutex`, `commit_sem`, `lp_mutex`, `buds_lock`, and `space_lock` protect different state families. Changing access patterns without preserving these contracts can corrupt budgeting, TNC, or journal state.
- Conditional inline stubs for disabled encryption/security/xattr must match the semantics of enabled builds.
- `struct ubifs_info` is broad and highly coupled; field lifetime changes can cause mount/unmount, recovery, or sysfs use-after-free problems.
- Budgeting is mandatory before dirtying inodes or pages; bypassing the declared budgeting APIs risks overcommitting flash space.

## Test/Build Signals
- Build signals include `CONFIG_UBIFS_FS` with and without xattr, security, fscrypt, authentication, debug, and compat configurations.
- Functional signals include mount/unmount, writeback, fsync, journal replay after power-cut simulation, garbage collection, orphan cleanup, xattr operations, and encrypted/authenticated volume tests.
- Static build failures in this header usually indicate broad API drift because most UBIFS files include it.
