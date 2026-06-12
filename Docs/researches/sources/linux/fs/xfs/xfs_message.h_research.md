# Research: sources/linux/fs/xfs/xfs_message.h

## Purpose
`xfs_message.h` declares and wraps XFS logging, assertion, hex-dump, and experimental-feature warning interfaces. It gives the rest of XFS a uniform mount-aware logging API while preserving printk indexing and rate-limit/once variants.

## Important APIs/Data Structures
The main API is the macro family `xfs_emerg`, `xfs_alert`, `xfs_crit`, `xfs_err`, `xfs_warn`, `xfs_notice`, `xfs_info`, and debug-only `xfs_debug`. `xfs_alert_tag` routes panic-tagged alerts to `_xfs_alert_tag`. `xfs_printk_ratelimited` and `xfs_printk_once` provide generic wrappers, expanded into severity-specific macros. The header also declares `assfail`, `asswarn`, `xfs_hex_dump`, `xfs_buf_alert_ratelimited`, and `xfs_warn_experimental`. `enum xfs_experimental_feat` enumerates shrink, logged xattr, and zoned RT device warnings.

## Control Flow
Callers invoke severity macros, which first emit a printk index string via `printk_index_subsys_emit` and then call `xfs_printk_level`. Rate-limited variants create a static `DEFINE_RATELIMIT_STATE` per callsite before invoking the severity macro. Once variants delegate to `DO_ONCE_LITE`. In non-debug builds, `xfs_debug` compiles to an empty statement.

## Dependencies
This header depends on `linux/once_lite.h`, kernel printk log-level constants, ratelimit helpers, `struct xfs_mount`, and `struct xfs_buf`. Its declarations are implemented by `xfs_message.c` and used broadly by platform, mount, recovery, DAX failure, pNFS, and cache code.

## Integration Points
`xfs_platform.h` includes this header so most XFS files get the logging macros transitively. `ASSERT` and corruption reporting paths eventually use `assfail` or `asswarn`. Mount opstate bits from `xfs_mount.h` are used by `xfs_warn_experimental` to suppress repeated warnings.

## Risks
Because the macro wrappers evaluate format strings for printk indexing, callsites must still pass valid printf-style arguments. The rate-limited macro creates static state per expansion, which is desirable for callsites but can surprise code expecting a shared limiter. `xfs_debug` disappears outside debug builds, so side effects must not be placed only in debug arguments.

## Test/Build Signals
Build validation comes from `__printf` annotations, missing symbol checks against `xfs_message.c`, and compile-time configuration of `DEBUG`. Runtime validation is visible in printk output format, rate-limited warning cadence, and absence of debug output in non-debug builds.
