# Research: sources/linux/drivers/mtd/chips/cfi_cmdset_0001.c

## Purpose

`cfi_cmdset_0001.c` implements the MTD CFI command-set driver for Intel/Sharp-style NOR flash command set 0001, with aliases for command sets 0003 and 0200. It turns a probed `map_info`/`cfi_private` pair into an `mtd_info`, installs read/write/erase/lock/OTP/power-management operations, applies vendor and JEDEC fixups, and drives low-level chip command sequences for reads, word writes, buffered writes, erases, block locks, OTP access, suspend/resume, and reboot reset.

## Important APIs and Data Structures

- Exported entry points are `cfi_cmdset_0001()`, `cfi_cmdset_0003()`, and `cfi_cmdset_0200()`.
- `cfi_intelext_chipdrv` is the `mtd_chip_driver` registered in `map->fldrv`; it supplies `.destroy = cfi_intelext_destroy`.
- The created `struct mtd_info` installs `_read`, `_write`, `_erase`, `_sync`, `_lock`, `_unlock`, `_is_locked`, `_suspend`, `_resume`, and a reboot notifier. When supported, fixups switch `_write` to buffered writes and `_writev`.
- `struct cfi_pri_intelext` in `cfi->cmdset_priv` holds the Intel extended query table and drives feature detection such as suspend, locking, OTP, and partition information.
- `struct flchip` state fields, mutexes, wait queues, `oldstate`, `in_progress_block_*`, and optional shared partition state coordinate access to physical chips.
- Fixup tables handle Intel, Sharp, ST, Atmel, and JEDEC-specific behavior, including FWH locking, write-buffer use, point support, power-up lock handling, and geometry quirks.

## Control Flow

`cfi_cmdset_0001()` allocates `mtd_info`, fills default MTD operations, reads the Intel primary extension table for real CFI devices, or applies JEDEC fixups for JEDEC mode. It applies generic fixups, initializes per-chip operation timeouts and wait queues, assigns `map->fldrv`, and calls `cfi_intelext_setup()`.

`cfi_intelext_setup()` computes total device size and erase-region metadata from the CFI geometry, allocates per-region lock maps, enables OTP callbacks under `CONFIG_MTD_OTP`, applies the partition fixup last, registers the reboot notifier, and returns the initialized MTD object. `cfi_intelext_partition_fixup()` can split hardware partitions into virtual `flchip` entries sharing a `flchip_shared` object so that erase/write ownership is arbitrated across partitions of the same physical die.

Chip access is mediated by `get_chip()`, `chip_ready()`, and `put_chip()`. These functions examine `flchip` state, wait on chip wait queues, arbitrate shared write/erase ownership, suspend erases when reads or writes are allowed outside the erase block, resume suspended erases, and reject access during shutdown.

Read and point operations are chip-boundary walkers. `cfi_intelext_read()` calls `do_read_onechip()` for each affected chip, placing the chip in array mode before `map_copy_from()`. `cfi_intelext_point()` and `cfi_intelext_unpoint()` manage direct-map access through `FL_POINT` and a reference counter when `map->virt` exists.

Writes follow either word or buffer paths. `cfi_intelext_write_words()` handles unaligned head/tail data by constructing full bus-width `map_word` values and calling `do_write_oneword()`. Buffered writes use `cfi_intelext_writev()` and `do_write_buffer()` to honor write-buffer boundaries, issue write-to-buffer commands, stream data from `kvec`s, confirm with `0xd0`, poll for completion, check status bits, and update `retlen`.

Erase is implemented by `cfi_intelext_erase_varsize()`, which delegates region walking to `cfi_varsize_frob()` and `do_erase_oneblock()`. The block routine enables VPP, issues clear-status and block-erase commands, polls with timeout handling, retries selected failures, maps protection and voltage errors to kernel errors, and returns the chip to a usable state.

Locking uses `cfi_intelext_lock()`, `cfi_intelext_unlock()`, and `cfi_intelext_is_locked()` around block-wise helpers that issue command `0x60` followed by lock or unlock subcommands and read status through JEDEC query mode. OTP support walks the protection-register layout from the Intel extension table and dispatches read, write, lock, or info actions.

Power management and teardown save power-up lock state when applicable, refuse suspend during active operations, place idle chips into `FL_PM_SUSPENDED`, restore array mode and locks on resume, reset all chips to array mode during reboot/unload, unregister the reboot notifier, and free CFI/erase metadata.

## Dependencies

This driver depends on the MTD map and CFI helper layers, including `map_read()`, `map_write()`, `map_copy_from()`, `map_word_*()` helpers, `cfi_read_pri()`, `cfi_fixup()`, `cfi_varsize_frob()`, XIP helpers, VPP control macros, and FWH lock helpers from `fwh_lock.h`.

It is selected by `CONFIG_MTD_CFI_INTELEXT` and optionally changes behavior under `CONFIG_MTD_OTP` and `CONFIG_MTD_XIP`.

## Integration Points

- Generic CFI/JEDEC probing calls `cfi_cmdset_0001()` when the chip reports command set 0001, 0003, or 0200.
- The returned `mtd_info` exposes standard MTD operations to filesystems, block translation layers, UBI users, and MTD char/block interfaces.
- Reboot notifier integration resets chips before soft reboot so boot firmware remains executable from flash.
- XIP integration disables interrupts while flash is out of array mode and supports suspend/resume around pending interrupts.
- FWH and vendor fixups replace lock/write/point behavior for specific hardware families.

## Risks

- The file implements a complex state machine across `FL_READY`, `FL_STATUS`, `FL_ERASING`, suspend states, `FL_POINT`, `FL_SYNCING`, `FL_PM_SUSPENDED`, and `FL_SHUTDOWN`; changes can deadlock wait queues or resume the wrong operation.
- Shared hardware partition support recreates `cfi_private` and shares physical write/erase engines between virtual chips, making ownership and memory lifetime especially delicate.
- XIP paths run with interrupts disabled and require only `__xipram`-safe code; accidental calls to normal text can hang systems executing from flash.
- OTP and block-lock operations are irreversible or security-sensitive on real hardware.
- Timeout defaults and status-bit interpretation vary across vendors; fixup ordering affects correctness.
- Error paths in setup must free erase-region lock maps, command-set private data, and possibly replaced CFI structures without double-freeing shared state.

## Test and Build Signals

- Build configurations should cover `CONFIG_MTD_CFI_INTELEXT`, `CONFIG_MTD_OTP`, `CONFIG_MTD_XIP`, and `FORCE_WORD_WRITE` behavior.
- Probe tests should validate CFI and JEDEC devices, extension-table version fixups, erase-region geometry, write-buffer selection, FWH lock fixups, and hardware partition detection.
- Runtime tests should exercise reads across chip boundaries, unaligned writes, buffered writes crossing write-buffer boundaries, erases across variable erase regions, lock/unlock/is_locked, OTP info/read/write/lock, suspend/resume during idle and active operations, and reboot reset.
- Useful failure signals are kernel messages for region-size mismatch, status timeouts, bad VPP, protected blocks returning `-EROFS`, and suspend refusal due to active operations.
