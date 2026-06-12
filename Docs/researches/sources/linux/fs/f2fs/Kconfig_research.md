# Research: sources/linux/fs/f2fs/Kconfig

## Purpose

This Kconfig file defines the build-time feature switches for F2FS. It controls whether the filesystem is built and which optional capabilities, diagnostics, xattrs, ACLs, security labels, compression algorithms, IO statistics, and lock behavior are compiled in.

## Important APIs/Data Structures

- Main symbol: `F2FS_FS`, a tristate depending on `BLOCK`.
- Feature symbols: `F2FS_STAT_FS`, `F2FS_FS_XATTR`, `F2FS_FS_POSIX_ACL`, `F2FS_FS_SECURITY`, `F2FS_CHECK_FS`, `F2FS_FAULT_INJECTION`, `F2FS_FS_COMPRESSION`, algorithm symbols for LZO/LZO-RLE/LZ4/LZ4HC/ZSTD, `F2FS_IOSTAT`, and `F2FS_UNFAIR_RWSEM`.
- Selects include `BUFFER_HEAD`, `NLS`, `CRC32`, `FS_IOMAP`, compression/decompression libraries, `FS_ENCRYPTION_ALGS`, and `FS_POSIX_ACL`.

## Control Flow

Kconfig selection controls which object files and code sections become part of the build. Enabling `F2FS_FS` selects common dependencies. Enabling encryption selects xattr support. POSIX ACL and security labels depend on xattrs. Compression enables the general compression feature, while individual algorithm symbols select matching library backends.

## Dependencies

The file depends on kernel Kconfig symbols for block devices, encryption, POSIX ACLs, compression libraries, and block cgroup support. Its settings feed directly into preprocessor guards in F2FS C files and the F2FS Makefile.

## Integration Points

- `fs/f2fs/Makefile` uses these symbols to include optional objects such as `acl.o`, `xattr.o`, `compress.o`, `debug.o`, and `iostat.o`.
- `compress.c` uses the algorithm symbols to populate the compression backend table.
- `acl.h` and `acl.c` depend on `CONFIG_F2FS_FS_POSIX_ACL`.

## Risks

- Feature dependency mistakes can produce link failures, such as compiling ACL code without xattr support or compression code without a backend library.
- Default-y optional symbols increase default kernel surface area.
- Compression algorithm configuration affects on-disk file accessibility for compressed files using a disabled backend.

## Test/Build Signals

- Build matrices should cover minimal `F2FS_FS`, xattr-only, ACL/security, compression with each algorithm, and all features enabled.
- Kconfig dependency testing should verify impossible combinations are not selectable.
