# Research: sources/linux/fs/ocfs2/cluster/masklog.h

## Purpose
This header defines the OCFS2 cluster logging mask system. It provides the bit assignments, mask storage representation, efficient test/set/clear helpers for 32-bit and 64-bit architectures, logging macros, errno filtering, BUG logging, and sysfs init/shutdown declarations.

## Important APIs and Data Structures
`ML_*` constants classify logging domains such as TCP, messages, heartbeat, DLM, quorum, cluster, error, notice, and kthread activity. `struct mlog_bits` stores mask words sized for 64 possible bits. `mlog()` and `mlog_ratelimited()` are the primary caller macros. `mlog_errno()` suppresses expected transient errors while logging unexpected failures. `mlog_bug_on_msg()` logs details and then BUGs.

## Control Flow
Callers compile a mask from `MLOG_MASK_PREFIX` plus the supplied domain bits. If the mask is allowed by `ML_ALLOWED_BITS`, the macro calls `__mlog_printk()`, whose implementation applies runtime allow/deny masks. Build-time configuration `CONFIG_OCFS2_DEBUG_MASKLOG` determines whether non-error/non-notice debug calls remain reachable or compile away.

## Dependencies
The header depends on Linux task/sched definitions, ratelimit support, kobject/sysfs types, and architecture word size. Runtime support comes from `masklog.c`.

## Integration Points
Cluster modules define `MLOG_MASK_PREFIX` before including this header to tag all local `mlog()` calls with a subsystem bit. `sys.c` exposes the controls under the o2cb sysfs hierarchy by calling `mlog_sys_init()`.

## Risks
The comment warns that new logging flags must also be added to `masklog.c`; otherwise no sysfs control is created. Because `ML_ERROR` and `ML_NOTICE` are high bits that default to enabled, sensitive call sites should choose levels carefully. `mlog_bug_on_msg()` is fatal and must only guard impossible invariants.

## Test and Build Signals
Build signals include correct macro expansion on 32-bit and 64-bit word sizes, and no references to disabled debug masks when `CONFIG_OCFS2_DEBUG_MASKLOG` is off. Runtime signals include ratelimited logging, errno filtering for expected statuses, and sysfs mask changes affecting `mlog()` output.
