# Research: sources/linux/fs/jffs2/xattr.h

## Purpose
This header defines JFFS2's in-memory xattr contracts and the compile-time public interface for the xattr subsystem. It lets the rest of JFFS2 compile cleanly both when xattr support is enabled and when it is configured out.

## Important APIs/Data Structures
`struct jffs2_xattr_datum` represents a persisted xattr name/value datum, including raw-node linkage, prefix, xid, version, CRC, hash key, payload pointers, lengths, flags, and reference count. `struct jffs2_xattr_ref` represents a reference from an inode cache to a datum, or during scanning, an `(ino, xid)` pair. `XREF_DELETE_MARKER` marks deleted xrefs in the low bit of `xseqno`, and `is_xattr_ref_dead` tests that bit.

## Control Flow
When `CONFIG_JFFS2_FS_XATTR` is enabled, the header exposes initialization, mount rebuild, cleanup, scanning setup, inode deletion/free hooks, GC hooks, verification, VFS xattr get/set/list helpers, and namespace handlers. When disabled, most subsystem calls become no-ops, `jffs2_build_xattr_subsystem` succeeds with `0`, `jffs2_verify_xattr` reports complete with `1`, and handler/list hooks are null.

## Dependencies
The header depends on Linux xattr and list APIs plus JFFS2 types declared elsewhere, such as `jffs2_sb_info`, `jffs2_inode_cache`, and `jffs2_raw_node_ref`. It conditionally references security xattr support through `CONFIG_JFFS2_FS_SECURITY`.

## Integration Points
Core JFFS2 mount, scan, inode eviction, GC, VFS operation setup, and security initialization include this header to discover the xattr API. The handler symbols declared here are defined by xattr namespace implementation files and consumed by the handler array in `xattr.c`.

## Risks
The unions in `jffs2_xattr_ref` mean `ic`/`ino` and `xd`/`xid` are phase-dependent; using pointer fields before build-time binding would be unsafe. Disabled-config macros hide behavior and can mask missing test coverage if only non-xattr builds are exercised. The header also encodes ownership expectations for xattr payload pointers but does not enforce them.

## Test/Build Signals
Builds should cover `CONFIG_JFFS2_FS_XATTR=y` and disabled configurations, plus `CONFIG_JFFS2_FS_SECURITY` on/off. Compile failures around handler declarations, null listxattr assignment, or security init stubs would indicate integration drift.
