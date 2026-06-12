# Research: sources/linux/drivers/mtd/nand/raw/diskonchip.c

## Purpose
This driver binds the legacy M-Systems DiskOnChip 2000, Millennium, and Millennium Plus NAND ASICs into the raw NAND/MTD stack. It probes fixed memory windows, identifies DiskOnChip variants, adapts their unusual command/data pipelines to NAND operations, performs DiskOnChip hardware ECC correction through the generic Reed-Solomon library, and handles NFTL/INFTL media-header based partition and bad-block-table setup.

## Important APIs/Data Structures
- `struct doc_priv`: per-device controller state, including mapped address, ASIC ID, floor/chip selection, media-header pages, Reed-Solomon decoder, and variant-specific late initialization hook.
- `doc_ecc_decode()`, `doc200x_enable_hwecc()`, `doc200x_calculate_ecc()`, and `doc200x_correct_data()`: convert DiskOnChip ECC syndromes into generic RS corrections and integrate them with `nand_ecc_ctrl`.
- `doc200x_exec_op()` and `doc2001plus_exec_op()`: NAND controller `exec_op` implementations for older DiskOnChip and Millennium Plus register protocols.
- `nftl_partscan()`, `inftl_partscan()`, `nftl_scan_bbt()`, and `inftl_scan_bbt()`: discover media headers, derive partitions, and create BBTs at DiskOnChip-specific locations.
- Module parameters include `doc_config_location`, `try_dword`, `no_ecc_failures`, `no_autopart`, `show_firmware_partition`, and `inftl_bbt_write`.

## Control Flow
Module init calls `init_nanddoc()`, either probing `doc_config_location` or scanning the architecture-specific `doc_locations[]` table. `doc_probe()` reserves and maps the memory window, resets/enables the ASIC, validates `ChipID` and the toggle bit, rejects aliases, allocates `nand_chip` plus `doc_priv`, initializes the controller ops, configures OOB/BBT policy, selects variant setup through `doc2000_init()`, `doc2001_init()`, or `doc2001plus_init()`, then runs `nand_scan()` and variant `late_init()`. Runtime NAND operations select floor/chip, issue variant-specific command/address/data cycles, wait for ready, and run ECC hooks during page I/O. Exit walks `doclist`, unregisters MTD devices, cleans NAND state, releases memory mappings, and frees the RS decoder.

## Dependencies
- Raw NAND and MTD partition APIs from `<linux/mtd/rawnand.h>`, `<linux/mtd/mtd.h>`, and `<linux/mtd/partitions.h>`.
- DiskOnChip register definitions from `<linux/mtd/doc2000.h>` and NFTL/INFTL media structures from `<linux/mtd/inftl.h>`.
- Generic Reed-Solomon support from `<linux/rslib.h>`.
- Low-level I/O mapping and memory-region reservation helpers.

## Integration Points
- Registers MTD devices directly after DiskOnChip-specific BBT/media-header scanning rather than relying on the generic automatic BBT scan.
- Provides NAND controller ops consumed by the raw NAND core, while still using legacy chip callbacks through the ECC and BBT paths.
- Publishes partitions derived from NFTL/INFTL media headers, optionally hiding firmware/header areas unless `show_firmware_partition` is set.
- Links multiple discovered devices through the module-local `doclist`.

## Risks
- The probe path intentionally writes to candidate memory windows to identify the ASIC, so incorrect probe addresses can disturb unrelated memory-mapped devices.
- Partition scanning mutates NAND/MTD geometry after `nand_scan()` to model NFTL virtual erase sizes, which is fragile against NAND core internals.
- `no_ecc_failures` can suppress ECC failures and may hide real data corruption.
- INFTL writable BBT support is limited, and multi-floor INFTL devices are explicitly unsupported.
- The driver uses legacy fixed address probing and variant-specific timing/pipeline sequences, making it sensitive to platform mapping and hardware timing quirks.

## Test/Build Signals
- Build requires the DiskOnChip Kconfig path and the DiskOnChip/NFTL headers to stay synchronized with the raw NAND core.
- Useful runtime signals are probe logs for found/rejected DiskOnChip windows, toggle-test failures, detected chips per floor, media-header discovery, and BBT creation errors.
- Hardware validation should cover READID, full page read/write with ECC correction, NFTL/INFTL partition discovery, bad-block-table persistence, and cleanup across multiple probed windows.
