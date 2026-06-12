# Research: sources/linux/fs/ocfs2/cluster/masklog.c

## Purpose
This file implements OCFS2 cluster mask-based logging control. It stores allow/deny bitmasks, prints formatted log messages when masks permit, and exposes per-mask sysfs attributes under the o2cb kset.

## Important APIs and Data Structures
Global `mlog_and_bits` and `mlog_not_bits` hold enabled and explicitly denied masks and are exported for mask tests in macros. `__mlog_printk()` formats and emits messages with task name, pid, CPU, function, line, severity prefix, and caller-supplied format. `mlog_sys_init()` registers the `logmask` kset, and `mlog_sys_shutdown()` unregisters it.

`struct mlog_attribute` binds one sysfs attribute to one `ML_*` bit. The static `mlog_attrs` table maps all declared mask names to readable/writable sysfs files.

## Control Flow
At init, `mlog_sys_init()` populates the default attribute list, names the kset `logmask`, attaches it to the parent o2cb kset, and registers it. Reading an attribute reports `allow`, `deny`, or `off` depending on the current masks. Writing `allow`, `deny`, or `off` updates `mlog_and_bits` and `mlog_not_bits`. `__mlog_printk()` first checks allow/deny masks, selects kernel log level from `ML_ERROR` or `ML_NOTICE`, and otherwise emits info-level messages.

## Dependencies
The file depends on Linux module, kernel, seq/proc-related includes, sysfs/kobject infrastructure through `masklog.h`, string parsing, task context, and printk. It is tied to the mask definitions in `masklog.h`; adding a new bit requires updating this file's attribute table.

## Integration Points
All OCFS2 cluster files use `mlog()`/`mlog_errno()` macros from `masklog.h`; this implementation provides the runtime mask state and sysfs controls. `sys.c` initializes masklog under `/sys/fs/o2cb`.

## Risks
The mask table must stay in sync with `ML_*` definitions. Sysfs writes accept prefix-like fixed strings via `strncasecmp`, so callers should write exact documented values. Logging decisions are global, not per-cluster or per-mount, and verbose masks can significantly affect timing-sensitive cluster paths.

## Test and Build Signals
Build signals include exported `__mlog_printk`, `mlog_and_bits`, and `mlog_not_bits` resolving for all cluster objects. Runtime signals include `/sys/fs/o2cb/logmask/*` files showing default `ERROR` and `NOTICE` as allowed, writes changing mask state, and messages appearing or disappearing according to allow/deny settings.
