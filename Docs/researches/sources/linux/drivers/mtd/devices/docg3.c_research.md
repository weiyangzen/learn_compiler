# Research: sources/linux/drivers/mtd/devices/docg3.c

## Purpose
This file implements an MTD NAND-like driver for M-Systems/Sandisk DiskOnChip G3 devices. It manages cascaded chips, page/OOB access, hardware Hamming and BCH ECC, bad-block table loading, erase/write operations, sysfs protection keys, debugfs status, and platform-driver binding.

## Important APIs and Data Structures
- Private structures: `struct docg3` and `struct docg3_cascade` from `docg3.h`.
- MTD callbacks installed by `doc_set_driver_info`: `_erase`, `_read_oob`, `_write_oob`, and `_block_isbad`.
- OOB layout: `nand_ooblayout_docg3_ops`, exposing ECC bytes 7-14 and free bytes 0-6 plus 15.
- ECC helpers: `doc_read_page_ecc_init`, `doc_write_page_ecc_init`, `doc_get_bch_hw_ecc`, and `doc_ecc_bch_fix_data`.
- Platform driver: `g3_driver`, bound by name `"docg3"` and optional compatible `"m-systems,diskonchip-g3"`.

## Control Flow
Probe maps the platform memory resource, allocates a cascade, initializes a BCH decoder, then probes up to four floors. Each floor is selected by device ID, optionally resets the ASIC, enters normal mode, verifies chip ID and inverse ID, configures MTD geometry, initializes Hamming ECC, reloads the bad-block table, registers partitions, and creates debugfs entries. Sysfs files are created per detected floor for DPS key status and key insertion.

Read operations enter through `doc_read_oob`. The function translates an MTD offset into paired plane blocks, page, and offset, prepares the read sequence, initializes ECC, reads requested data and OOB, captures hardware BCH syndrome bytes, checks protection/sequence errors, optionally corrects full-page data with the kernel BCH decoder, updates MTD ECC stats, and finishes by deselecting the floor back to zero.

Write operations enter through `doc_write_oob`. OOB-only calls can be cached for a later data write. Data writes validate page/OOB alignment, prepare or synthesize OOB, call `doc_write_page` per page, let hardware generate ECC when requested, issue program confirm, and poll operation status. Erase translates the range into paired blocks and calls `doc_erase_block` per erase unit.

Suspend iterates floors, deasserts chip enable, waits for powerdown readiness, then puts the ASIC into powerdown. Resume performs IPL reads to wake the device.

## Dependencies
The driver depends on platform resources, I/O memory accessors, MTD core and partition parsers, BCH library, bit reversal, debugfs, sysfs device attributes, tracepoints from `docg3.h`, and many register/command constants defined in the header.

## Integration Points
`drivers/mtd/devices/Kconfig` selects BCH and bitreverse support for `MTD_DOCG3`, and the Makefile adds `-I$(src)` for trace header resolution. The driver registers MTD partitions using `"cmdlinepart"` and `"saftlpart"` probes. It exposes protection controls via sysfs and diagnostic registers through each MTD debugfs directory.

## Risks
The source explicitly notes the lack of public hardware specification, so timings and NOP delays are empirical. The driver assumes a 16-bit data bus and lacks IPL write support. OOB caching for separate OOB-then-data writes is dangerous under concurrent writers, as the comments acknowledge. ECC correction only runs on full data pages in non-raw mode and data blocks past reserved block ranges. Probe allocates the BBT before `max_block` is set, which makes the sizing logic worth reviewing carefully in this code snapshot.

## Test and Build Signals
Build requires `CONFIG_MTD_DOCG3`, BCH support, bitreverse, and trace include resolution. Runtime signals include detection of floor 0, correct chip ID/inverse ID, successful BBT reload, partition registration, ECC corrected/failed stats on reads, erase/write status without plane failure bits, sysfs DPS key files, debugfs register reads, and suspend/resume across all detected floors.
