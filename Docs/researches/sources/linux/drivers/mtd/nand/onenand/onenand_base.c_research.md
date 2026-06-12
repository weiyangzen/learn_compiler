# Research: sources/linux/drivers/mtd/nand/onenand/onenand_base.c

## Purpose

`onenand_base.c` is the generic OneNAND MTD implementation. It probes OneNAND/Flex-OneNAND devices, fills the `mtd_info` callback table, implements register-command sequencing, BufferRAM caching, reads, writes, OOB access, erase, lock/unlock, panic write, OTP handling, bad-block integration, and teardown.

## Important APIs/Data Structures

The exported APIs are `onenand_scan()` and `onenand_release()`, which board/controller glue calls after preparing `struct mtd_info` and `struct onenand_chip`. Core callback implementations include `onenand_command()`, `onenand_wait()`, `onenand_read_oob()`, `onenand_write_oob()`, `onenand_erase()`, `onenand_block_isbad()`, `onenand_block_markbad()`, `onenand_lock()`, `onenand_unlock()`, `onenand_suspend()`, and `onenand_resume()`. Key state lives in `struct onenand_chip`, especially `base`, `read_word`, `write_word`, `command`, `wait`, `bbt_wait`, BufferRAM helpers, geometry fields, option bits, `bbm`, `page_buf`, `oob_buf`, `verify_buf`, locks, and wait queues. OOB placement is expressed through `mtd_ooblayout_ops` variants for 32/64-byte, 128-byte, and Flex-OneNAND OOB layouts.

## Control Flow

`onenand_scan()` installs default hooks where controller glue did not provide overrides, probes IDs through `onenand_probe()`, allocates page/OOB buffers, initializes lock state, selects the OOB layout, fills MTD callbacks, optionally unlocks the full device, and scans the bad-block table. Runtime MTD calls take the OneNAND device lock with `onenand_get_device()`, execute a command through the chip hook, wait for completion, update ECC and BufferRAM state, and release the device. Reads use read-while-load for normal large-page devices and a simpler MLC path for 4 KiB page devices. Writes program BufferRAM then flash, optionally using cache programming and write verification. Erase uses multiblock erase when possible and falls back to block-by-block erase for small ranges, 4 KiB-page chips, and Flex-OneNAND erase regions. Flex-OneNAND setup reads or changes SLC/MLC boundaries and recalculates erase regions and exposed size.

## Dependencies

The file depends on Linux MTD core types, OneNAND register definitions from `<linux/mtd/onenand.h>`, partition registration APIs, interrupt/completion/waitqueue primitives, memory allocation, jiffies timeouts, and raw I/O helpers. Optional behavior is controlled by compile-time symbols such as `CONFIG_MTD_ONENAND_VERIFY_WRITE` and `CONFIG_MTD_ONENAND_OTP`.

## Integration Points

Platform glue such as OMAP2 and Samsung drivers supplies `struct onenand_chip` register accessors, wait routines, BufferRAM transfer helpers, chip probe hooks, or unlock hooks before calling `onenand_scan()`. The MTD core reaches this file through callbacks installed in `mtd_info`. Bad-block handling integrates with `onenand_bbt.c` through `this->scan_bbt`, `onenand_bbt_read_oob()`, `this->bbt_wait`, and `struct bbm_info`. `mtd_device_unregister()` and allocated BBT/buffer cleanup are centralized in `onenand_release()`.

## Risks

Register write order in `onenand_command()` is hardware-sensitive. BufferRAM tracking must stay consistent across DDP boundaries, 2-plane operation, and read-while-load or data can be returned from the wrong RAM. ECC handling intentionally treats some corrected read errors as success while still updating stats, so callers depend on correct `retlen` and stats behavior. Flex-OneNAND boundary changes can corrupt unerased blocks, which is why the code checks OOB erased state before changing PI boundaries. OTP lock commands are irreversible on real devices. The default BBT and lock paths assume geometry fields and `badblockpos` are already correct.

## Test/Build Signals

Build signals are successful compilation of the OneNAND core object and controller glue that references `onenand_scan()`/`onenand_release()`. Runtime signals include correct OneNAND ID logs, valid MTD size/erase geometry, selected OOB layout without warnings, successful initial unlock, BBT scan completion, read/write/erase MTD tests with ECC stats behaving as expected, OTP callbacks only when enabled, and clean `mtd_device_unregister()` on driver removal.
