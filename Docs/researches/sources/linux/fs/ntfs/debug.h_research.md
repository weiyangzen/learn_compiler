# Research: sources/linux/fs/ntfs/debug.h

## Purpose
`debug.h` declares and macro-wraps NTFS warning, error, and debug logging. It provides no-op debug macros for non-DEBUG builds and function-name injection for warning/error calls.

## Important APIs/data structures
- In DEBUG builds, `debug_msgs`, `__ntfs_debug`, and `ntfs_debug_dump_runlist` are available.
- In non-DEBUG builds, `ntfs_debug` and `ntfs_debug_dump_runlist` compile to dead-code no-ops while still type-checking arguments through `no_printk` or `(void)`.
- `__ntfs_warning`/`ntfs_warning` and `__ntfs_error`/`ntfs_error` are always available and annotated with printf format checking.
- `ntfs_handle_error(struct super_block *sb)` is declared for error handling integration.

## Control flow
- `ntfs_debug(f, ...)` expands to `__ntfs_debug(__FILE__, __LINE__, __func__, ...)` only when DEBUG is defined.
- `ntfs_warning` and `ntfs_error` always pass `__func__` into their implementation helpers.
- Non-DEBUG debug calls are compiled away without runtime work.

## Dependencies
- Includes `<linux/fs.h>` and `runlist.h`.
- Depends on `struct super_block` and `struct runlist_element`.

## Integration points
- Included across NTFS source files for consistent logging and volume error signaling.
- Runlist dump declarations support diagnostics in attribute/runlist-heavy paths.

## Risks
- Because `ntfs_error` can trigger `ntfs_handle_error`, replacing debug/warning calls with error calls changes filesystem state handling.
- Non-DEBUG builds hide debug diagnostics entirely, so production troubleshooting depends on warning/error coverage.
- Macro formatting depends on GCC-style variadic macro support and kernel printf checking.

## Test/build signals
- Build should validate both DEBUG and non-DEBUG macro expansions.
- Static checks should ensure format strings and arguments match the annotated implementations.
