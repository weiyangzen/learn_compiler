# Research: sources/linux/drivers/misc/genwqe/genwqe_driver.h

## Purpose
Provides common GenWQE driver declarations and lightweight helpers shared by the GenWQE source files in this subset.

## Important APIs/Data Structures
Defines `DRV_VERSION` as `2.0.25` and `GENWQE_MAX_MINOR` as the static character-device minor limit. Declares `ddcb_requ_alloc()`, `ddcb_requ_free()`, and `genwqe_crc32()`. Defines `genwqe_hexdump()` for device-prefixed debug hex dumps.

## Control Flow
Only `genwqe_hexdump()` has executable logic: it formats a prefix using `GENWQE_DEVNAME` and the PCI device name, then calls `print_hex_dump_debug()`.

## Dependencies
Includes Linux core types, cdev, lists, kthread, scatterlist, IOMMU, locks, platform device, printk, endian helpers, and the public GenWQE card ABI header.

## Integration Points
Included by DDCB layouts and utilities. The version string is copied into debug data and printed in debugfs. The minor limit is used by character-device creation.

## Risks
This header exposes only a small subset of shared declarations; many concrete structures come from `card_base.h` and the public ABI header. Any version or minor-limit change has user-visible effects. `genwqe_hexdump()` emits debug data that may include hardware command contents.

## Test/Build Signals
Compile signals are successful inclusion across GenWQE C files without duplicate declarations. Runtime signals include consistent driver version reporting and debug hexdumps when dynamic debug is enabled.
