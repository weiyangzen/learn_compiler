# Research: sources/linux/fs/jffs2/Kconfig

## Purpose
This file defines the Kconfig interface for enabling JFFS2 and its optional features. It controls base filesystem availability, debug verbosity, write buffering, summary support, extended attributes, POSIX ACLs, security labels, compressor selection, and the default compression mode.

## Important APIs and Data Structures
The important symbols are `JFFS2_FS`, `JFFS2_FS_DEBUG`, `JFFS2_FS_WRITEBUFFER`, `JFFS2_FS_WBUF_VERIFY`, `JFFS2_SUMMARY`, `JFFS2_FS_XATTR`, `JFFS2_FS_POSIX_ACL`, `JFFS2_FS_SECURITY`, `JFFS2_COMPRESSION_OPTIONS`, `JFFS2_ZLIB`, `JFFS2_LZO`, `JFFS2_RTIME`, `JFFS2_RUBIN`, and the compression-mode choice symbols `JFFS2_CMODE_NONE`, `JFFS2_CMODE_PRIORITY`, `JFFS2_CMODE_SIZE`, and `JFFS2_CMODE_FAVOURLZO`.

## Control Flow
Selecting `JFFS2_FS` requires `MTD` and selects `CRC32`. Optional write-buffering defaults on for JFFS2 and enables support needed by NAND, transparent-ECC NOR, and DataFlash. XATTR support gates ACL and security-label support; ACL support selects `FS_POSIX_ACL`. Compression options are normally hidden behind `JFFS2_COMPRESSION_OPTIONS`, with zlib and rtime defaulting on and LZO/Rubin defaulting off unless explicitly chosen.

## Dependencies
The configuration depends on the MTD subsystem, CRC32, FS POSIX ACL support, zlib inflate/deflate libraries, and LZO compression/decompression libraries. It also coordinates with the JFFS2 Makefile, which uses these symbols to include or omit object files.

## Integration Points
Kernel builds consume these symbols to compile the JFFS2 object set and expose user-visible configuration choices. The ACL, xattr, security, summary, write-buffer, and compressor source files are included only when their symbols are enabled. Runtime behavior in the filesystem depends on the selected compressor set and default compression mode.

## Risks
Disabling compressors can make existing JFFS2 images unreadable if they contain nodes compressed by omitted algorithms. Enabling experimental or less common compressors can produce images older kernels or bootloaders cannot read. ACL and security-label support silently depend on XATTR support. Write-buffering is required for several flash types, so disabling it can remove support for common NAND/DataFlash deployments.

## Test and Build Signals
Build signals are visible in generated configuration and object inclusion: `CONFIG_JFFS2_FS=m/y` builds `jffs2.o`, write-buffering builds `wbuf.o`, ACL builds `acl.o`, and selected compressors build their corresponding `compr_*.o` files. Runtime signals include successful mounting on MTD devices, expected debug output level, available xattr/ACL/security-label behavior when configured, and compatibility of compressed images with the enabled compressor set.
