# Research: sources/linux/drivers/mtd/chips/cfi_cmdset_0020.c

## Purpose
This file implements the MTD command-set driver for CFI primary or alternate command set `0x0020`, the ST Advanced Architecture flash command set. It converts CFI geometry discovered by probe code into an `mtd_info` NOR device and provides read, buffered write, vector write, erase, lock, unlock, suspend, resume, sync, and destroy callbacks.

## Important APIs and Data Structures
- Public entry point: `cfi_cmdset_0020(struct map_info *map, int primary)`, exported with `EXPORT_SYMBOL_GPL`.
- Driver registration object: `cfi_staa_chipdrv`, installed into `map->fldrv` once setup succeeds.
- MTD callbacks installed by `cfi_staa_setup`: `_read`, `_write`, `_writev`, `_erase`, `_sync`, `_lock`, `_unlock`, `_suspend`, and `_resume`.
- Core private state comes from `struct cfi_private` in `map->fldrv_priv`; per-chip state is held in `struct flchip`, including mutex, waitqueue, timing fields, state, and oldstate.
- ST extended query data is held as `struct cfi_pri_intelext` in `cfi->cmdset_priv`.

## Control Flow
`cfi_cmdset_0020` optionally reads and validates the ST extended query table with `cfi_read_pri`, byte-swaps key fields, initializes per-chip timing and waitqueues, then calls `cfi_staa_setup`. Setup allocates `mtd_info`, constructs erase regions from `cfi->cfiq->EraseRegionInfo`, validates aggregate region size, fills MTD capabilities, and takes a module reference.

Reads flow through `cfi_staa_read`, which splits a request by chip and calls `do_read_onechip`. That helper waits for an idle/status state, can suspend an erase if the feature table advertises erase suspend, copies bytes through `map_copy_from`, and resumes erase state when necessary.

Writes flow through `cfi_staa_write_buffers`, chunked by write-buffer boundaries, into `do_write_buffer`. The helper waits for readiness, enables VPP, issues buffer-write setup, streams words, confirms programming, polls status, adjusts timing heuristics, clears error bits, and returns `-EROFS` for lock failures or `-EIO` for other status failures. `cfi_staa_writev` adds ECC-page buffering over repeated `mtd_write` calls.

Erase, lock, and unlock each operate block-by-block, wait for legal chip states, issue ST/Intel-style command sequences, poll status, and wake waiters. Suspend and sync iterate all chips and transition only idle-compatible states.

## Dependencies
This file depends on MTD map and CFI infrastructure from `<linux/mtd/map.h>`, `<linux/mtd/cfi.h>`, and `<linux/mtd/mtd.h>`. It uses geometry-aware helpers and macros such as `CMD`, `map_read`, `map_write`, `map_copy_from`, `map_word_*`, `cfi_read_pri`, `cfi_send_gen_cmd`, `cfi_udelay`, `cfi_interleave`, `ENABLE_VPP`, and `DISABLE_VPP`.

## Integration Points
`gen_probe.c` calls this driver from `check_cmd_set` when the CFI command set is `P_ID_ST_ADV` and `CONFIG_MTD_CFI_STAA` is enabled, or via dynamic symbol lookup for modules. Map drivers receive the resulting `mtd_info` from `do_map_probe`/`mtd_do_chip_probe`, then expose it through normal MTD registration. `map_destroy` later calls `cfi_staa_destroy`, which frees `cmdset_priv` and `cfi`.

## Risks
The implementation is state-machine heavy and relies on precise chip state transitions, wakeups, and status-register modes. `cfi_staa_unlock` only calls `do_unlock_oneblock` once instead of looping over `len`, which may be intentional for this command set but is surprising compared with lock and erase paths. `cfi_staa_writev` has fragile page-buffer accounting around partial final writes and checks `thislen != ECCBUF_SIZE` after a shorter final write. Several sleeps and timeouts are fixed and hardware dependent. Misreported CFI geometry can cause bad erase-region construction or out-of-range chip splitting.

## Test and Build Signals
The file builds when ST Advanced Architecture CFI support is selected. Useful validation signals are successful CFI probe logs, correct erase-region output, MTD read/write/erase tests across chip and buffer boundaries, lock/unlock behavior on protected blocks, suspend/resume under active erases, and module unload without leaks. Compile coverage should include the command-set driver with `CONFIG_MTD_CFI_STAA` and map-based NOR probing.
