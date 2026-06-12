# Research: sources/linux/fs/ntfs/debug.c

## Purpose
`debug.c` implements NTFS logging support for warnings, errors, optional debug messages, and debug-only runlist dumps. It centralizes formatting of messages with device IDs and function names.

## Important APIs/data structures
- `__ntfs_warning(const char *function, const struct super_block *sb, const char *fmt, ...)` emits warning messages, rate-limited outside DEBUG builds.
- `__ntfs_error(const char *function, struct super_block *sb, const char *fmt, ...)` emits error messages, rate-limited outside DEBUG builds, and calls `ntfs_handle_error(sb)`.
- Under `DEBUG`, global `debug_msgs` gates verbose debug output through `__ntfs_debug`.
- Under `DEBUG`, `ntfs_debug_dump_runlist(const struct runlist_element *rl)` prints VCN/LCN/length rows, including special negative LCN labels.

## Control flow
- Warning/error helpers build a `struct va_format` from variadic arguments, choose whether to include `sb->s_id`, select debug or rate-limited kernel print functions based on `DEBUG`, and end the varargs.
- Error logging additionally invokes the NTFS error handler when a superblock is available.
- Debug messages return immediately unless `debug_msgs` is nonzero.
- Runlist dumping iterates until it reaches an element with zero length and formats negative LCN sentinels separately from physical LCNs.

## Dependencies
- Includes `debug.h`; `pr_fmt` uses `KBUILD_MODNAME`.
- Depends on kernel `pr_warn`, `pr_err`, `pr_debug`, rate-limited variants, `struct va_format`, `struct super_block`, and `struct runlist_element`.
- Calls `ntfs_handle_error`, declared in `debug.h` and implemented elsewhere.

## Integration points
- `debug.h` macros route `ntfs_warning`, `ntfs_error`, and `ntfs_debug` calls from the rest of the NTFS driver into this file.
- Error messages are coupled to volume error handling via `ntfs_handle_error`.
- Debug runlist dumps support runlist mapping/allocation diagnostics in attribute and compression code.

## Risks
- `__ntfs_error` can have side effects beyond logging because it calls `ntfs_handle_error`; callers should not use it for benign diagnostic paths.
- DEBUG and non-DEBUG builds differ in rate limiting and availability of debug output, so log-dependent behavior must not be assumed.
- Runlist dump assumes a properly terminated runlist; corrupt or unterminated arrays could overrun in debug builds.

## Test/build signals
- Build should cover both DEBUG and non-DEBUG configurations.
- Tests or manual probes should verify warning/error formatting with and without a superblock, rate-limited behavior in non-DEBUG builds, and special LCN labels in runlist dumps.
