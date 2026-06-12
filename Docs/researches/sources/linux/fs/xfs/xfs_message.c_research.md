# Research: sources/linux/fs/xfs/xfs_message.c

## Purpose
`xfs_message.c` implements the runtime side of XFS diagnostic output. It centralizes mount-aware printk formatting, assertion reporting, panic-tag escalation, buffer I/O alert rate limiting, hex dumps, and one-time warnings for experimental features.

## Important APIs/Data Structures
Key exported functions are `xfs_printk_level`, `_xfs_alert_tag`, `asswarn`, `assfail`, `xfs_hex_dump`, `xfs_buf_alert_ratelimited`, and `xfs_warn_experimental`. `__xfs_printk` is the common formatter that prefixes messages with `XFS (<s_id>)` when a mounted superblock is available. `struct va_format` carries variadic arguments through printk. `enum xfs_experimental_feat`, declared in the header, indexes a local feature table containing the feature name and mount opstate warning bit.

## Control Flow
Normal logging enters through macros in `xfs_message.h`, reaches `xfs_printk_level`, formats the variable arguments, emits the message, and optionally dumps a stack trace for high error levels. Alert-tagged logging checks `xfs_panic_mask`, prints an alert, and triggers `BUG_ON` when the configured panic tag matches. Assertion helpers print warning or emergency messages and then either warn or bug depending on debug configuration. Experimental feature warnings assert the enum range, verify table size at build time, and emit only once per mount opstate bit via `xfs_should_warn`.

## Dependencies
This file depends on platform/kernel logging facilities from `xfs_platform.h`, error policy values such as `xfs_error_level` and `xfs_panic_mask`, mount state from `xfs_mount.h`, `xfs_globals.bug_on_assert`, Linux rate limiting, `WARN_ON`, `BUG`, `print_hex_dump`, and per-buftarg rate-limit state exposed through `struct xfs_buf`.

## Integration Points
All XFS code using `xfs_err`, `xfs_warn`, `xfs_notice`, and related macros integrates with this implementation. Recovery and mount code in this work item rely on it for corruption, recovery, shutdown, and feature messages. Buffer alert rate limiting is used by I/O paths that need more aggressive per-target suppression than global printk rate limiting.

## Risks
The panic-tag path intentionally converts configured alerts into kernel bugs, so incorrect tags or overbroad panic masks can turn recoverable alerts into fatal failures. `xfs_printk_level` parses kernel log level strings to decide stack traces; malformed levels simply skip the trace. `xfs_warn_experimental` relies on enum/table alignment, guarded by `BUILD_BUG_ON`.

## Test/Build Signals
Compile-time signals include `__printf` checking from the header, the feature-table `BUILD_BUG_ON`, and `ASSERT` coverage in debug builds. Runtime signals are kernel log prefixes containing the mount id, stack traces when `xfs_error_level >= XFS_ERRLEVEL_HIGH`, rate-limit suppression behavior, and one warning per experimental feature opstate bit.
