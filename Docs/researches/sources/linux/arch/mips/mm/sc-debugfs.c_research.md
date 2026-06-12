# Research: sources/linux/arch/mips/mm/sc-debugfs.c

## Purpose
Exposes a debugfs control surface for MIPS secondary-cache prefetch state. It lets developers query and toggle L2 prefetching through a simple file.

## Important APIs/data structures
- `sc_prefetch_read()` returns `Y` or `N` by calling `bc_prefetch_is_enabled()`.
- `sc_prefetch_write()` parses a boolean from userspace and calls `bc_prefetch_enable()` or `bc_prefetch_disable()`.
- `sc_prefetch_fops` binds the read/write handlers.
- `sc_debugfs_init()` creates `l2cache/prefetch` under `mips_debugfs_dir` via `late_initcall()`.

## Control flow
The late init hook creates a debugfs directory and file. Reads format the current prefetch state into a two-byte buffer, while writes parse userspace text into a boolean and forward the state change to the global bcache operations layer.

## Dependencies
Depends on `asm/bcache.h` for cache-ops hooks, `asm/debug.h` for the MIPS debugfs root, and standard debugfs/uaccess helpers.

## Integration points
Acts as a userspace-visible facade over secondary-cache implementations such as `sc-mips.c` that actually define prefetch enable/disable behavior through `bcops`.

## Risks
The interface assumes the global `bcops` implementation supports prefetch control meaningfully. Debugfs has no policy layer, so users can perturb cache behavior on live systems.

## Test/build signals
Presence of `late_initcall()` and `debugfs_create_*` shows this is optional debug plumbing. It is only useful on builds with debugfs and a secondary-cache implementation that wires prefetch operations.
