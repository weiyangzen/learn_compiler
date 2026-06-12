# Research: sources/linux/fs/erofs/Kconfig

## Purpose
This Kconfig file defines EROFS filesystem support and optional feature switches for debugging, xattrs, ACLs, security labels, file-backed images, compression algorithms, hardware decompression, on-demand fscache access, per-CPU decompression workers, and page-cache sharing.

## Important APIs/Data Structures
Primary symbols include `EROFS_FS`, `EROFS_FS_DEBUG`, `EROFS_FS_XATTR`, `EROFS_FS_POSIX_ACL`, `EROFS_FS_SECURITY`, `EROFS_FS_BACKED_BY_FILE`, `EROFS_FS_ZIP`, `EROFS_FS_ZIP_LZMA`, `EROFS_FS_ZIP_DEFLATE`, `EROFS_FS_ZIP_ZSTD`, `EROFS_FS_ZIP_ACCEL`, `EROFS_FS_ONDEMAND`, `EROFS_FS_PCPU_KTHREAD`, `EROFS_FS_PCPU_KTHREAD_HIPRI`, and `EROFS_FS_PAGE_CACHE_SHARE`.

## Control Flow
There is no runtime control flow. Kconfig dependency and select rules determine which EROFS source files and kernel support libraries are compiled by the Makefile.

## Dependencies
The base filesystem depends on `BLOCK` and selects CRC32, FS_IOMAP, and optional libraries such as LZ4, XZ, ZLIB, ZSTD, CRYPTO, NETFS, FSCACHE, CACHEFILES, XXHASH, and ACL support depending on selected features.

## Integration Points
The symbols are consumed by `fs/erofs/Makefile` and conditional compilation in EROFS headers and source files. They also shape user-visible mount and runtime capabilities, including compressed-file access and deprecated fscache on-demand mode.

## Risks
Feature combinations matter: page-cache sharing excludes on-demand mode, algorithm support must match on-disk images, and hardware decompression is explicitly experimental. Disabling compression support makes compressed images unreadable.

## Test/Build Signals
Build matrix signals include base EROFS, each compression algorithm, file-backed mode, fscache mode, DAX/direct IO interactions, and page-cache sharing. Configurations should fail cleanly when required dependencies are unavailable.
