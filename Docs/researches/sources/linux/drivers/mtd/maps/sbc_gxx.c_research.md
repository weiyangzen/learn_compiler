# Research: sources/linux/drivers/mtd/maps/sbc_gxx.c

## Purpose
This file maps the paged flash window on Arcom SBC-MediaGX, SBC-GXm, and SBC-GX1 boards into the MTD subsystem. The hardware exposes up to 16 MiB of x8 Intel StrataFlash through a 16 KiB memory window and two I/O paging registers, so the driver supplies custom map read/write/copy callbacks.

## Important APIs/Data Structures
The central object is `sbc_gxx_map`, a `struct map_info` with custom 8-bit accessors. `partition_info` defines three fixed partitions: boot, data, and application. `page_in_window`, `iomapadr`, and `sbc_gxx_spin` track and protect the currently selected flash page.

## Control Flow
`init_sbc_gxx()` maps the fixed window at `WINDOW_START`, reserves the paging I/O ports at `PAGE_IO`, probes the flash with `do_map_probe("cfi_probe")`, and registers fixed partitions with `mtd_device_register()`. All read/write paths call `sbc_gxx_page()` before touching the memory window; bulk copy functions split transfers at 16 KiB page boundaries. `cleanup_sbc_gxx()` unregisters the MTD device, destroys the map probe result, unmaps the window, and releases the I/O region.

## Dependencies
The file depends on x86-style I/O port access (`outw()`), `ioremap()`, MTD map APIs, and the CFI probe/Intel command-set stack selected elsewhere in the build.

## Integration Points
It is a legacy `module_init()` map driver rather than a platform driver. It exposes partitioned MTD devices directly and relies on the MTD block/char layers to provide user-visible access.

## Risks
The global `page_in_window` cache must stay synchronized with hardware paging; any external modification of `PAGE_IO` would corrupt accesses. The driver does not request the memory window with `request_mem_region()`, only the paging ports. Fixed partition sizes assume the board layout and may not match all deployed flash sizes.

## Test/Build Signals
Build requires MTD map and partition support plus architecture I/O helpers. Runtime success is indicated by the IO/MEM printk, a successful CFI probe, and three created MTD partitions.
