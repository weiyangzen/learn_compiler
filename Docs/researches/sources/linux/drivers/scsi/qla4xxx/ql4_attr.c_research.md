# Research: sources/linux/drivers/scsi/qla4xxx/ql4_attr.c

## Purpose
This file implements qla4xxx sysfs attributes for firmware dumps and SCSI host metadata. It exposes raw firmware dumps for 8xxx adapters and read-only host attributes such as firmware version, serial number, iSCSI version, board ID, firmware state, port counts, model, build metadata, load source, and uptime.

## Important APIs/data structures
Public functions are `qla4_8xxx_alloc_sysfs_attr()` and `qla4_8xxx_free_sysfs_attr()`. The binary `fw_dump` attribute uses `qla4_8xxx_sysfs_read_fw_dump()` and `qla4_8xxx_sysfs_write_fw_dump()`. Host attributes are declared with `DEVICE_ATTR` and gathered into `qla4xxx_host_groups`.

## Control flow
Reading `fw_dump` returns zero unless dump reading is active, then copies from `ha->fw_dump`. Writing `0` clears dump-reading/dumped flags and reloads the minidump template; writing `1` makes a captured dump readable; writing `2` requests reset/dump collection if the 8xxx device is ready and this function can own reset. Host show functions fetch `scsi_qla_host` from the device and format cached state, sometimes issuing mailbox queries first.

## Dependencies
The file depends on `ql4_def.h`, `ql4_glbl.h`, `ql4_dbg.h`, kernel sysfs and device attribute APIs, SCSI host conversion helpers, firmware state/about-firmware mailbox helpers, 8xxx device-state accessors, and 83xx reset ownership helpers.

## Integration points
Probe code creates the binary dump attribute through `qla4_8xxx_alloc_sysfs_attr()` and removes it through `qla4_8xxx_free_sysfs_attr()`. The exported `qla4xxx_host_groups` is attached to the SCSI host template so standard host attributes appear under the host device. Firmware dump state interacts with minidump allocation and qla4xxx recovery paths.

## Risks
The `fw_dump` write handler mutates `buf[1]` and expects short numeric input from sysfs. Reset-trigger writes manipulate shared IDC/device state and must only affect supported adapters. Several host attributes return `-ENOSYS` for 40xx hardware. `fw_load_src` can print a null string if firmware reports an unknown load source.

## Test/build signals
Useful signals include successful sysfs file creation/removal, readable host attributes, correct `fw_dump` state transitions for writes 0/1/2, minidump template reload after clearing a dump, and no reset request when device state or reset ownership conditions are not met.
