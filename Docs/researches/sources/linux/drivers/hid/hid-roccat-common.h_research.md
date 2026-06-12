# Research: sources/linux/drivers/hid/hid-roccat-common.h

## Purpose
This header defines the shared protocol and macro layer used by newer ROCCAT HID drivers. It exposes common command constants, packed control/device structures, common USB helper prototypes, and macros for declaring binary sysfs attributes.

## Important APIs/Data Structures
`ROCCAT_COMMON_COMMAND_CONTROL` identifies the shared control command. `struct roccat_common2_control` is the packed command/value/request report used for status and selection. `struct roccat_common2_device` stores ROCCAT char-device claim state, minor number, and a mutex. The `ROCCAT_COMMON2_BIN_ATTRIBUTE_*` macros generate read/write callbacks and `struct bin_attribute` definitions.

## Control Flow
The header itself has no runtime flow, but its generated callbacks call `roccat_common2_sysfs_read()` and/or `roccat_common2_sysfs_write()` with a fixed command and size. Drivers instantiate these macros to create their class device binary files.

## Dependencies
The header depends on Linux USB and type definitions, plus file/kobject/bin-attribute types supplied by included kernel headers in users of the header.

## Integration Points
ROCCAT KonePure, Ryos, Savu, Lua-adjacent code, and other device drivers use these declarations to avoid repeating control-transfer and binary sysfs boilerplate. The structures integrate with `<linux/hid-roccat.h>` char-device registration in the C drivers.

## Risks
Macro-generated symbol names must be unique within each C file. The macros enforce full-size binary read/write semantics through the common helpers, which may not fit devices needing partial access. Any layout change to `struct roccat_common2_device` affects all common2 drivers.

## Test/Build Signals
Build is the primary validation: every macro instantiation must compile into valid callbacks and attributes. Runtime signals are covered by the device-specific drivers that expose these generated files.
