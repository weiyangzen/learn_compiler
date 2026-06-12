# Research: sources/linux/arch/x86/kernel/cpu/mtrr/if.c

## Purpose
This file implements the user-facing `/proc/mtrr` interface and ioctl API for legacy MTRR management. It translates proc writes and ioctl requests into `mtrr_add*()` / `mtrr_del*()` operations, tracks per-file usage counts, and exposes current MTRR register state through `seq_file`.

## Important APIs/Data Structures
- `mtrr_strings[]` and `mtrr_attrib_to_str()`: cache-type string mapping.
- `mtrr_write()`: parses text commands like `base=... size=... type=...` and `disable=...`.
- `mtrr_ioctl()`: handles native and compat `MTRRIOC_*` commands for add/set/del/get operations.
- `mtrr_close()`: automatically releases file-owned MTRRs based on reference counts stored in `FILE_FCOUNT(file)`.
- `mtrr_seq_show()`: emits the `/proc/mtrr` textual listing.
- `mtrr_if_init()`: procfs registration entry point.

## Control Flow
On initialization, `mtrr_if_init()` checks whether any MTRR or legacy MTRR-like capability exists, then creates `/proc/mtrr`. Opening the file requires `CAP_SYS_ADMIN`. Reads go through `mtrr_seq_show()`, which enumerates all variable ranges via `mtrr_if->get()`. Writes and ioctls parse user arguments, call the common MTRR APIs, and optionally track per-file ownership counts so `mtrr_close()` can undo entries automatically when the file is released.

## Dependencies
- Depends on `mtrr.h`, `asm/mtrr.h`, procfs, seq_file, user-copy helpers, capability checks, and the common MTRR APIs from `mtrr.c`.

## Integration Points
- Front-end for the common MTRR core: all mutations end up in `mtrr_add()`, `mtrr_add_page()`, `mtrr_del()`, or `mtrr_del_page()`.
- Uses `mtrr_if->get()` and `num_var_ranges` supplied by the selected backend/common core.

## Risks
- User input parsing is intentionally simple and legacy-oriented; malformed strings or partial compat translations can be error-prone.
- Auto-release semantics depend on accurate per-file reference counting.
- The proc interface exposes low-level hardware state and is privileged, but bugs here can still mis-handle refcounts or leak inconsistent information.

## Test/Build Signals
- Build signal: the whole proc interface is gated by `CONFIG_PROC_FS`; otherwise none of these entry points exist.
- Runtime signal: `/proc/mtrr` creation confirms initialization, while open failures (`-EPERM`, `-ENXIO`, `-EIO`) reflect platform state.
- Compatibility signal: ioctl handling explicitly supports both native and 32-bit compat structures.
