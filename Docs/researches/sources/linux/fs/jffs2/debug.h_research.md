# Research: sources/linux/fs/jffs2/debug.h

## Purpose
Defines the JFFS2 debug configuration macros, subsystem-specific logging helpers, and prototypes/wrappers for debug check and dump functions.

## Important APIs/data structures
- `jffs2_dbg(level, fmt, ...)` gates `pr_debug()` by `CONFIG_JFFS2_FS_DEBUG`.
- `JFFS2_ERROR`, `JFFS2_WARNING`, `JFFS2_NOTICE`, and `JFFS2_DEBUG` standardize messages with PID and function context.
- Subsystem log macros include `dbg_readinode`, `dbg_fragtree`, `dbg_dentlist`, `dbg_noderef`, `dbg_inocache`, `dbg_summary`, `dbg_fsbuild`, `dbg_memalloc`, and `dbg_xattr`.
- Wrapper macros either call the real `__jffs2_dbg_*` helpers or compile to no-ops.

## Control flow
Compile-time flags derived from `CONFIG_JFFS2_FS_DEBUG` enable or suppress categories. Sanity checks are enabled by default through `JFFS2_DBG_SANITY_CHECKS`, while paranoia checks and dumps require debug level greater than zero. Call sites can invoke the wrapper names without local `#ifdef` blocks.

## Dependencies
- Includes Linux printk and scheduler headers for logging and `current` task context.
- Prototypes refer to JFFS2 superblock, inode, eraseblock, and buffer types declared through including translation units.

## Integration points
- Included by `nodelist.h`, making debug macros visible across much of JFFS2.
- Real implementations live in `debug.c`.
- Controls diagnostic behavior in nodelist, erase, GC, compression, memory allocation, scan/build, and read-inode code.

## Risks
- Wrapper macros with empty definitions can hide side effects if callers pass expressions with effects.
- High debug levels can materially change runtime cost and failure behavior because paranoia/dump paths may walk large structures and call `BUG()`.
- The `jffs2_dbg_dump_buffer` enabled macro dereferences `*buf` in this version, so call-site expectations must be checked carefully if enabled.

## Test/build signals
- Build with `CONFIG_JFFS2_FS_DEBUG=0`, `1`, and `2` to catch conditional prototype and macro issues.
- Runtime logs should appear only at the intended debug levels.
- No-op builds should not emit unused-function problems in translation units that only call debug wrappers.
