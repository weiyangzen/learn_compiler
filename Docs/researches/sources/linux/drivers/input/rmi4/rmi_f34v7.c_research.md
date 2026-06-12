# Research: sources/linux/drivers/input/rmi4/rmi_f34v7.c

## Purpose
Implements the Synaptics RMI4 Function 34 v7+ firmware flashing protocol. It handles bootloader status, partition-table reads, image-container parsing, erase/write/read commands, and the v7 reflash sequence.

## Important APIs/Data Structures
The file operates on `struct f34_data` and its `v7` union member. It uses `struct f34v7_data_1_5` for command transactions, `struct partition_table` for flash layout, `struct container_descriptor` and `struct image_header_10` for firmware images, and `struct image_metadata` for parsed image content. Exported entry points are `rmi_f34v7_probe()`, `rmi_f34v7_start_reflash()`, and `rmi_f34v7_do_reflash()`.

## Control Flow
Probe reads bootloader ID, infers bootloader version, initializes completion state, reads v7 queries, reads the flash partition table, and records block counts/physical addresses. `start_reflash()` parses the supplied image, verifies flash config presence, then enters flash programming if the device is not already in bootloader mode. `do_reflash()` enables F34 IRQs, refreshes bootloader version, parses image metadata, validates bootloader config size, erases application partitions, writes flash config and partition table, resets/re-scans PDT, writes firmware and UI config, and conditionally writes display config and guest code. Command helpers write partition IDs, block numbers, transfer lengths, payloads, and wait for idle completions.

## Dependencies
Depends on `rmi_f34.h`, RMI read/write/scan helpers, completions, firmware buffers, jiffies/timeouts, unaligned little-endian helpers, and page-size-limited payload transfer. Command completion is signaled by F34 attention handling in `rmi_f34.c`.

## Integration Points
Called by the generic F34 update path when bootloader version is 7 or later. It uses the same `update_progress` and `update_status` fields consumed by F34 sysfs. It also invokes `rmi_scan_pdt()` after partition-table programming so the core rediscovers the bootloader-mode device layout.

## Risks
This is a high-risk firmware path: image parsing trusts container offsets inside the firmware blob, and block counts must match device partition metadata exactly. The source snapshot includes suspicious duplicate `case v7_CMD_READ_CONFIG` and duplicated `return 0` text. Command completion depends on F34 IRQs and correct status decoding; timeout or flash-status failures abort the update.

## Test/Build Signals
Build signals are the three exported v7 functions resolving against `rmi_f34.c`. Runtime tests should use known-good and malformed v7 images, verify partition-table parsing, check block-size mismatch failures, exercise erase/write timeout paths, and confirm update progress reaches completion with optional display/guest partitions.
