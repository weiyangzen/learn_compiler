# Research: sources/linux/fs/erofs/xattr.h

## Purpose

This header is the local interface between EROFS xattr/ACL code and the rest of the filesystem. It includes EROFS internals plus Linux xattr and POSIX ACL declarations, then conditionally exposes real functions or no-op fallbacks depending on kernel configuration.

## Important APIs/Data Structures

- `erofs_xattr_handlers` is declared when xattr support is enabled and resolves to `NULL` when disabled.
- `erofs_xattr_prefixes_init()` and `erofs_xattr_prefixes_cleanup()` are real functions with xattr support and inline no-ops without it.
- `erofs_listxattr` is declared as the listxattr implementation or defined as `NULL` when xattrs are disabled.
- `erofs_get_acl` is declared when POSIX ACL support is enabled and defined as `NULL` otherwise.
- `erofs_xattr_fill_inode_fingerprint()` and `erofs_inode_has_noacl()` are always declared because callers may be built under feature combinations that provide their definitions elsewhere or rely on config-controlled compilation.

## Control Flow

- Include-time configuration selects whether superblock setup can install xattr handlers and listxattr support.
- With `CONFIG_EROFS_FS_XATTR=n`, callers such as `super.c` can still call prefix init/cleanup safely because the inline versions return success or do nothing.
- With `CONFIG_EROFS_FS_POSIX_ACL=n`, inode operation tables can use the `NULL` ACL hook value rather than a real function pointer.

## Dependencies

- `internal.h` provides EROFS core types such as `struct erofs_inode_fingerprint` and superblock/inode helpers used by function signatures.
- `<linux/posix_acl_xattr.h>` and `<linux/xattr.h>` provide ACL and xattr handler types.
- The header depends on Kconfig symbols `CONFIG_EROFS_FS_XATTR` and `CONFIG_EROFS_FS_POSIX_ACL` to keep call sites simple across feature sets.

## Integration Points

- `super.c` includes this header to set `sb->s_xattr`, initialize long xattr prefixes, clean them up, and compile regardless of xattr support.
- `xattr.c` provides the real implementations for the exported declarations.
- Inode operation setup in adjacent EROFS code can use `erofs_get_acl` and `erofs_listxattr` as function pointers without open-coding configuration checks.

## Risks

- The unconditional declarations for fingerprint and ACL-filter helpers require matching build guards in implementation and call sites; mismatched configuration can cause link errors.
- The `#define erofs_listxattr (NULL)` and similar function-pointer fallbacks are convenient but can hide accidental direct calls when a caller expects executable code.
- Since this header bridges optional features, adding new xattr APIs should provide a safe disabled configuration behavior at the same time.

## Test/Build Signals

- Build signal: all combinations of EROFS xattr and POSIX ACL Kconfig options should compile without unresolved symbols.
- Integration signal: when xattrs are disabled, mounted superblocks should have `sb->s_xattr == NULL` and no listxattr function; when enabled, VFS xattr operations should route into `xattr.c`.
- Regression signal: adding a new xattr call site should not require local `#ifdef` blocks if this header can provide a correct stub.
