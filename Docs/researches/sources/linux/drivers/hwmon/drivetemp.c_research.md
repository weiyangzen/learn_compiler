# Research: sources/linux/drivers/hwmon/drivetemp.c

## Purpose
This file implements a SCSI class-interface hwmon client that reports SATA drive temperatures through ATA pass-through commands. It prefers ATA SCT temperature reporting and falls back to SMART attributes 194 or 190 when SCT is unavailable or blacklisted.

## Important APIs and Data Structures
- `struct drivetemp_data` tracks the SCSI device, instantiating device, hwmon device, local 512-byte ATA/SMART buffer, selected `get_temp` function, discovered SCT limit flags, and cached temperature limits.
- `drivetemp_scsi_command()` builds an ATA PASS-THROUGH(16) CDB and executes it with `scsi_execute_cmd()`.
- `drivetemp_ata_command()` wraps SMART feature commands.
- `drivetemp_get_smarttemp()` reads SMART values, verifies checksum, and extracts temperature from attributes 190/194.
- `drivetemp_get_scttemp()` reads SCT status and returns input, lowest, or highest temperature.
- `drivetemp_identify_sata()` validates ATA Information VPD page 0x89, checks SATA/SCT/SMART capabilities, applies a model blacklist, discovers limits from the SCT data table, and selects the read backend.
- `drivetemp_read()` and `drivetemp_is_visible()` implement the modern hwmon `read` and `is_visible` API.

## Control Flow
At module init, the driver registers a `class_interface` with SCSI. For each matching SCSI device, `drivetemp_add()` allocates state, validates that the device is a disk or zoned block disk, identifies SATA capability through VPD data, chooses SCT or SMART temperature access, and registers a `drivetemp` hwmon device. Reads call the selected backend for live temperature values or return cached SCT limit values. Removal scans the global device list, unregisters the hwmon device, and frees the state.

## Dependencies
The driver depends on SCSI core class interfaces, ATA constants and identify helpers, SCSI VPD page 0x89, ATA PASS-THROUGH(16), hwmon `*_with_info` registration, list management, and block request operation types for data-in/data-out ATA tunneling.

## Integration Points
Integration is automatic for SCSI devices with a parent `scsi_device`. The hwmon device is registered under the SCSI generic device parent with name `drivetemp` and exposes `temp1_input`, optional SCT history (`lowest`, `highest`), and optional SCT limits (`min`, `max`, `lcrit`, `crit`). The chip channel advertises thermal-zone registration through `HWMON_C_REGISTER_TZ`.

## Risks
- ATA pass-through polling can interact badly with some drives; the file includes an SCT avoid-list for Toshiba DT01ACA models because SCT polling can trigger command timeouts under write load.
- SMART temperature attributes are vendor-defined and ambiguous; the fallback intentionally ignores many edge cases and attribute 231.
- The global `drivetemp_devlist` has no explicit locking in this file, so correctness relies on SCSI class-interface callback serialization assumptions.
- VPD page validation is strict; missing ATA Information VPD prevents binding even if the drive might otherwise answer pass-through commands.
- SCT limits are cached at identify time and may not reflect later firmware changes.

## Test and Build Signals
Build coverage requires SCSI, ATA, and hwmon support. Runtime tests should cover SATA devices with SCT, SCT data table limits, SMART-only fallback, checksum failure, non-SATA disks, zoned block devices, blacklisted model prefix behavior, add/remove cycles, and read behavior for invalid SCT temperature bytes.
