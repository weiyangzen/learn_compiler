# Research: sources/linux/drivers/mtd/nand/onenand/onenand_samsung.c

## Purpose

`onenand_samsung.c` supports Samsung S3C6400, S3C6410, and S5PC110 OneNAND controllers. It adapts the generic OneNAND core to Samsung controller register layouts, command mapping, pseudo BufferRAM behavior on S3C64xx, DMA-backed BufferRAM reads on S5PC110, lock handling, PM resume unlock, and platform-device registration.

## Important APIs/Data Structures

The central state object is `struct s3c_onenand`, containing the MTD pointer, platform device, SoC type, controller register bases, AHB command window, pseudo page/OOB buffers, command mapping callbacks, optional DMA base, physical base, and completion. Platform entry points are `s3c_onenand_probe()`, `s3c_onenand_remove()`, `s3c_pm_ops_suspend()`, and `s3c_pm_ops_resume()`. Important OneNAND hooks include `s3c_onenand_readw()`, `s3c_onenand_writew()`, `s3c_onenand_wait()`, `s3c_onenand_command()`, `s3c_onenand_bbt_wait()`, `s3c_unlock_all()`, and `s5pc110_read_bufferram()`.

## Control Flow

Probe allocates adjacent `mtd_info` and `onenand_chip` storage plus global Samsung state, selects SoC-specific setup from the platform device ID, maps resources, prepares pseudo BufferRAM buffers for S3C64xx or DMA resources for S5PC110, then calls `onenand_scan()` and registers partitions from optional platform data. S3C64xx operations use a command-map window: reads fill emulated BufferRAM buffers from `CMD_MAP_01`, programs write buffered data through the same mapping, and erase/unlock commands go through `CMD_MAP_10`. S5PC110 mostly uses generic OneNAND hooks but overrides chip probe and page-sized BufferRAM reads with DMA or PIO fallback. PM suspend waits for the chip state, while resume unlocks all blocks.

## Dependencies

The driver depends on the generic OneNAND core, Samsung register definitions in `samsung.h`, MTD partition registration, platform resources and platform device IDs, DMA mapping, IRQ/completion support, I/O accessors, and optional board-supplied `onenand_platform_data`.

## Integration Points

The supported platform IDs are `s3c6400-onenand`, `s3c6410-onenand`, and `s5pc110-onenand` under the `samsung-onenand` platform driver. The file integrates with `onenand_base.c` by overriding low-level hooks before `onenand_scan()`. It integrates with the MTD core through `mtd_device_register()` and with suspend/resume through `dev_pm_ops`.

## Risks

The file uses a single static `onenand` pointer, so it is structured for one active controller instance. S3C64xx pseudo BufferRAM must mirror the generic core's current BufferRAM selection exactly. Several register accesses are intentionally ignored or emulated for the generic probe path, so unexpected generic-core changes could hit "Illegal access" paths. S5PC110 DMA only handles aligned page-sized transfers and must correctly fall back for vmalloc, unaligned, or partial buffers. Resume blindly unlocks all blocks.

## Test/Build Signals

Build signals include successful compilation of the Samsung OneNAND platform driver with `samsung.h` offsets and OneNAND core symbols. Runtime signals include successful platform ID match, resource mapping, OneNAND scan logs, MTD registration, sync burst read status logging when enabled, no controller error/ECC error logs during reads, successful lock/unlock status checks, and clean `onenand_release()` on remove.
