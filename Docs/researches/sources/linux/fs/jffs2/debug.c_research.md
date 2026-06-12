# Research: sources/linux/fs/jffs2/debug.c

## Purpose
Implements optional JFFS2 debugging, sanity checking, paranoia checking, and dump routines for space accounting, fragment trees, node refs, eraseblock lists, buffers, and raw nodes.

## Important APIs/data structures
- `__jffs2_dbg_acct_sanity_check*()` verifies eraseblock and superblock accounting totals.
- `__jffs2_dbg_fragtree_paranoia_check*()` validates fragment tree invariants around `REF_PRISTINE` nodes.
- `__jffs2_dbg_acct_paranoia_check*()` recomputes per-block used/dirty/unchecked sizes from raw node refs.
- Dump helpers print node refs, eraseblock accounting, all block lists, fragtree contents, buffers, and decoded raw nodes.
- Uses `struct jffs2_sb_info`, `struct jffs2_eraseblock`, `struct jffs2_inode_info`, and raw node unions from the nodelist/JFFS2 headers.

## Control flow
Most functions are compiled only under `JFFS2_DBG_SANITY_CHECKS`, `JFFS2_DBG_PARANOIA_CHECKS`, or `JFFS2_DBG_DUMPS`. Locking wrappers acquire `erase_completion_lock` or `f->sem`, then call nolock variants. Checkers print detailed state and call `BUG()` on invariant violations. Dump routines walk lists, rbtrees, or flash data and print decoded state without changing filesystem contents.

## Dependencies
- Includes kernel logging, page, CRC, MTD, slab, and JFFS2 headers.
- Uses helpers and macros from `nodelist.h` and `debug.h`, including `ref_flags()`, `ref_offset()`, `frag_next()`, and endian converters.
- Reads flash via `jffs2_flash_read()` for prewrite and raw-node dumps.

## Integration points
- Called through macros in `debug.h` from allocation, GC, erase, nodelist, and write paths.
- Provides diagnostics for accounting bugs and flash corruption discovered during mount, write, erase, or GC.
- The dump routines support panic-time or debug-config analysis of JFFS2 internals.

## Risks
- Many routines intentionally call `BUG()` on mismatch, so enabling high debug levels changes failure behavior from warning to kernel stop.
- Dump routines assume internal structures are consistent enough to traverse; corrupt lists can cascade into crashes.
- `__jffs2_dbg_prewrite_paranoia_check()` allocates and reads the target region, adding runtime cost when paranoia checks are enabled.

## Test/build signals
- Compile with different `CONFIG_JFFS2_FS_DEBUG` levels to exercise conditional sections.
- Runtime signals are prefixed JFFS2 error/warning/debug messages and immediate BUGs on accounting mismatch.
- Useful validation is mounting, writing, erasing, and GC under debug config with no sanity/paranoia failures.
