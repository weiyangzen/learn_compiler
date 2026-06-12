# Research: sources/linux/drivers/input/rmi4/rmi_f34.h

## Purpose
Defines the shared data model and constants for RMI4 Function 34 firmware update code. It covers both legacy v5 firmware images/registers and v7+ partition/container-based bootloader protocols.

## Important APIs/Data Structures
Important constants include F34 register offsets, legacy commands, v7 data offsets, v7 commands, partition IDs, container IDs, and timeout values. Data structures include `struct rmi_f34_firmware` for v5 images, `struct f34v7_query_1_7`, `struct partition_table`, `struct container_descriptor`, `struct image_header_10`, `struct image_metadata`, `struct f34v5_data`, `struct f34v7_data`, and top-level `struct f34_data`. It declares `rmi_f34v7_start_reflash()`, `rmi_f34v7_do_reflash()`, and `rmi_f34v7_probe()`.

## Control Flow
The header itself has no executable flow, but it defines the state transitions used by `rmi_f34.c` and `rmi_f34v7.c`: probe fills bootloader/configuration identity and partition metadata; start reflash validates an image and enters flash programming; do reflash erases, writes partitions, and updates progress.

## Dependencies
Depends on Linux integer/endian types, bit macros, completions, firmware objects, and RMI function structures through the including C files. Packed structures mirror on-device or on-image binary layouts and are consumed with endian conversion helpers in the implementation files.

## Integration Points
This header is the contract between generic F34 sysfs/update orchestration and v7-specific flash programming. It also standardizes `f34_data.update_status`, `update_progress`, and `update_size` for sysfs progress reporting.

## Risks
Binary-layout structures are ABI-sensitive; field size, packing, endian handling, and offsets must match firmware files and device registers. Shared command names include both `CMD_V7_*` wire commands and `v7_CMD_*` internal commands, which can be confused in maintenance. `configuration_id` sizing depends on `CONFIG_ID_SIZE`.

## Test/Build Signals
Build signals are successful inclusion by both F34 implementation files and matching declarations for the v7 functions. Static validation should include structure offset checks where available, endian conversion use, and image parsing tests for known container and partition layouts.
