# Research: sources/linux/drivers/mtd/lpddr/lpddr_cmds.c

## Purpose
`lpddr_cmds.c` implements the command-set operations for LPDDR flash chips discovered through QINFO/PFOW. It creates an `mtd_info` and supplies read, point/unpoint, buffered write, erase, lock, and unlock operations.

## Important APIs/Data Structures
The exported entry point is `lpddr_cmdset(struct map_info *map)`. It uses `struct lpddr_private`, `struct qinfo_chip`, `struct flchip`, and `struct flchip_shared`. Important helpers are `get_chip()`, `chip_ready()`, `put_chip()`, `wait_for_ready()`, `do_write_buffer()`, and `do_erase_oneblock()`.

## Control Flow
`lpddr_cmdset()` allocates `mtd_info`, fills operation pointers, computes size/erase/write granularities from QINFO fields, and initializes chip/shared state. Normal operations first acquire the chip mutex and arbitrate shared write/erase ownership with `get_chip()`. Writes split vectored data on program-buffer boundaries and use PFOW buffered program commands. Erase iterates uniform erase blocks. `chip_ready()` can suspend erase for reads/pointing when supported, and `put_chip()` resumes suspended operations.

## Dependencies
The file depends on `linux/mtd/pfow.h`, `linux/mtd/qinfo.h`, map helpers, wait queues, mutexes, and command constants from the LPDDR/PFOW headers. It is called from `qinfo_probe.c`.

## Integration Points
The returned `mtd_info` integrates with the MTD core. The map driver's `pfow_base`, `fldrv_priv`, and map read/write hooks are the bridge to hardware.

## Risks
Concurrency is delicate because erase and write engines can be shared across hardware partitions. Timeout math relies on QINFO timing values; bad QINFO data can make waits too short or too long. TODOs note missing VPP, XIP, and OTP support.

## Test/Build Signals
Build requires `CONFIG_MTD_LPDDR`. Runtime signals include DSR error decoding, timeout messages, buffer program failures, erase failures, and lock/unlock status errors.
