# Research: sources/linux/fs/exfat/file.c

## Purpose

`file.c` implements regular-file VFS operations, inode attribute handling, truncate/fallocate behavior, exFAT-specific ioctls, fsync, read/write wrappers, valid-data-length zeroing, mmap page-write handling, and splice support.

## Important APIs/data structures

- Public APIs: `__exfat_truncate()`, `exfat_truncate()`, `exfat_getattr()`, `exfat_setattr()`, `exfat_ioctl()`, `exfat_compat_ioctl()`, and `exfat_file_fsync()`.
- Operation tables: `exfat_file_operations` and `exfat_file_inode_operations`.
- Important helpers: `exfat_cont_expand()`, `exfat_fallocate()`, `exfat_sanitize_mode()`, `exfat_extend_valid_size()`, `exfat_file_write_iter()`, `exfat_file_read_iter()`, `exfat_page_mkwrite()`, and label/attribute/FITRIM/shutdown ioctl helpers.
- Key state is in `struct exfat_inode_info`: `start_clu`, `flags`, `type`, `attr`, `valid_size`, hints, and truncate lock indirectly through inode paths.

## Control flow

Extending a file through setattr or fallocate calls `exfat_cont_expand()`, which allocates additional clusters, appends them to the existing chain, updates size/blocks/timestamps, and writes synchronously when needed. Shrinking uses `exfat_setattr()`, zeroes the partial tail block, updates i_size, then calls `exfat_truncate()` under the superblock lock. `__exfat_truncate()` writes the directory entry before freeing detached clusters to reduce power-failure exposure. Writes lock the inode, validate direct-I/O alignment, zero gaps from `valid_size` to write position, delegate to generic write, and sync as requested. Mmap writes and direct I/O update or zero around `valid_size`.

## Dependencies

This file depends on VFS file/inode APIs, generic read/write helpers, block-device flush/discard, LSM setattr hooks, fsnotify, compat ioctl support, FAT ioctl constants, allocation/truncation helpers, directory volume-label helpers, NLS conversion, and forced-shutdown state.

## Integration points

The operation tables are installed by `inode.c` for regular files. `namei.c` and directory operations reuse `exfat_ioctl()` for directory file descriptors. FITRIM delegates to `balloc.c`; volume-label ioctls delegate to `dir.c` and `nls.c`; truncate delegates to `fatent.c`, `cache.c`, and `inode.c`.

## Risks

The distinction between logical size, on-disk allocated size, and `valid_size` is critical for preventing stale data exposure. Truncate ordering intentionally writes directory metadata before freeing clusters; changing it can create power-failure corruption. Mode sanitization preserves exFAT read-only semantics rather than full POSIX chmod behavior. Forced shutdown must short-circuit all mutating and I/O paths. Direct I/O alignment checks must match both inode and block-device constraints.

## Test/build signals

Test signals include fallocate allocate-range, sparse write gaps, mmap write beyond `valid_size`, direct I/O alignment failures, truncate grow/shrink, chmod/read-only attribute ioctls, FITRIM, volume-label get/set, fsync after write, and forced-shutdown ioctl behavior. Build signals include `CONFIG_COMPAT` ioctl branches and generic file operation symbols.
