# Research: sources/linux/drivers/mtd/ubi/debug.c

## Purpose
`debug.c` provides UBI diagnostic dumping, debugfs control files, detailed erase-counter reporting, and optional fault-injection integration. It is not on the normal data path unless debug checks, debugfs controls, or fault injection are enabled, but its hooks influence I/O behavior through flags stored in `ubi->dbg`.

## Important APIs and Data Structures
- Dump helpers: `ubi_dump_flash()`, `ubi_dump_ec_hdr()`, `ubi_dump_vid_hdr()`, `ubi_dump_vol_info()`, `ubi_dump_vtbl_record()`, `ubi_dump_av()`, `ubi_dump_aeb()`, and `ubi_dump_mkvol_req()`.
- Global debugfs lifecycle: `ubi_debugfs_init()` creates `/sys/kernel/debug/ubi`; `ubi_debugfs_exit()` removes it.
- Per-device lifecycle: `ubi_debugfs_init_dev()` creates the `ubiX` debugfs directory and files; `ubi_debugfs_exit_dev()` removes them recursively.
- `dfs_file_read()` and `dfs_file_write()` implement simple scalar debugfs controls for checking and test flags.
- `eraseblk_count_fops` uses seq_file operations to expose physical-block erase counters.
- When `CONFIG_MTD_UBI_FAULT_INJECTION` is enabled, `DECLARE_FAULT_ATTR` instances and `should_fail_*()` wrappers back precise injected failures.
- `ubi_dbg_power_cut()` implements the legacy power-cut counter/range mechanism.

## Control Flow
Initialization is split into a global directory and per-device files. `ubi_debugfs_init()` returns immediately when debugfs is disabled, otherwise creates the root directory and, when configured, the global fault-injection subtree. `ubi_debugfs_init_dev()` creates per-device controls including `chk_gen`, `chk_io`, `chk_fastmap`, background-thread disablement, legacy bitflip/I/O/power-cut emulation, power-cut min/max, detailed erase-block information, and optional `emulate_failures`.

Debugfs reads obtain a live UBI reference with `ubi_get_device()`, map the dentry to the corresponding `ubi_debug_info` field, format a boolean, hex mask, or integer value, and drop the reference. Writes copy a bounded 15-byte string from user space, parse either boolean values or integer masks/ranges, update `ubi->dbg`, and release the UBI reference.

`detailed_erase_block_info` opens a seq_file whose private data is a referenced `struct ubi_device`. Iteration uses the seq position as the PEB number, skips bad blocks or unknown entries, and prints known erase counters from `ubi->lookuptbl[]` under `ubi->wl_lock`.

## Dependencies
This file depends on debugfs, seq_file, random/fault-injection support, MTD reads, UBI device lookup/refcounting, UBI wear-leveling lookup tables, and UBI media/header structures. It is compiled with optional branches for `CONFIG_DEBUG_FS` and `CONFIG_MTD_UBI_FAULT_INJECTION`.

## Integration Points
- `build.c` calls global debugfs init/exit during module lifecycle and per-device init/exit during attach/detach.
- `debug.h` exposes the dump helpers and inline predicates consumed by UBI I/O, EBA, fastmap, and wear-leveling code.
- I/O code can use fault flags to emulate ECC errors, bitflips, read/write/erase failures, all-0xFF reads, bad headers, and power cuts.
- Fastmap debugging is toggled through `chk_fastmap` and by `build.c` when the `fm_debug` module parameter is set.

## Risks
- Debugfs write parsing intentionally accepts tiny unstructured strings; invalid values return `-EINVAL`, but there is no locking around `ubi->dbg` field updates beyond the device reference.
- Fault injection can deliberately make attach, I/O, erase, and fastmap operations fail; tests using it must reset flags to avoid cross-test contamination.
- `eraseblk_count_seq_show()` returns errors from `ubi_io_is_bad()` directly; consumers should be prepared for partial seq output if media queries fail.
- Dump helpers print media metadata and hex dumps to the kernel log, which can be noisy and may expose data during debugging.

## Test/Build Signals
- Build matrix should cover `CONFIG_DEBUG_FS=n`, `CONFIG_DEBUG_FS=y`, and `CONFIG_MTD_UBI_FAULT_INJECTION=y`.
- Debugfs smoke tests should read and write every scalar per-device file and verify values persist in `ubi->dbg`.
- Fault-injection tests should validate that each `emulate_failures` mask is observable through the corresponding `ubi_dbg_is_*()` predicate in I/O paths.
- Seq-file tests should compare `detailed_erase_block_info` output with known wear-leveling erase counters on a small emulated MTD.
