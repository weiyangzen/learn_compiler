# Research: sources/linux/drivers/md/persistent-data/Kconfig

## Purpose
This Kconfig entry declares the device-mapper persistent-data library as `DM_PERSISTENT_DATA`. The help text describes it as a library for immutable on-disk data structures used by targets such as thin provisioning.

## Important APIs/data structures
No C APIs or data structures are defined here. The important symbol is `config DM_PERSISTENT_DATA`, declared as `tristate`, which allows the library to be built in, built as a module, or omitted.

## Control flow
Configuration flow is simple: selecting `DM_PERSISTENT_DATA` requires `BLK_DEV_DM` and automatically selects `CRC32` and `DM_BUFIO`. Those selected facilities are prerequisites for checksum handling and cached metadata block IO in the implementation files.

## Dependencies
The symbol depends on `BLK_DEV_DM`. It selects `CRC32` and `DM_BUFIO`, matching the implementation dependence on checksum helpers and the block manager's use of dm-bufio.

## Integration points
This file is the build-system entry point that lets device-mapper targets depend on the persistent-data library without naming every object file.

## Risks
If `DM_BUFIO` or checksum support is not selected, the block manager and metadata validators would not link correctly. Because this is a `tristate` library, users must also ensure dependent device-mapper targets use compatible built-in/module choices.

## Test/build signals
The direct build signal is whether `CONFIG_DM_PERSISTENT_DATA` causes the objects from the matching Makefile to compile and link. Configuration tests should verify `BLK_DEV_DM` gating and automatic selection of `CRC32` and `DM_BUFIO`.
