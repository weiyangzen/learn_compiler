# Research: sources/linux/include/uapi/linux/i2o-dev.h

## Purpose
This header defines the user-space ABI for legacy Intelligent I/O (I2O) controller access. It includes control ioctls, pass-through command records, HRT/LCT/status data structures, event registration and retrieval formats, class IDs, parameter operations, serial-number formats, adapter states, and vendor flash constants.

## Important APIs and Data Structures
Ioctls include `I2OGETIOPS`, `I2OHRTGET`, `I2OLCTGET`, `I2OPARMSET`, `I2OPARMGET`, software download/upload/delete, validation, HTML, event registration/get, and pass-through commands. Structs include `i2o_cmd_passthru`, `i2o_cmd_hrtlct`, `i2o_cmd_psetget`, `i2o_sw_xfer`, `i2o_evt_id`, `i2o_evt_info`, `i2o_hrt`, `i2o_lct`, and `i2o_status_block`.

## Control Flow
User space opens an I2O control device, enumerates controllers, retrieves HRT/LCT topology, gets or sets parameters, registers for event masks, reads queued events, or sends pass-through and software-transfer requests.

## Dependencies
It includes `<linux/ioctl.h>` and `<linux/types.h>`.

## Integration Points
The file integrates with the legacy I2O control driver and management utilities that inspect controller topology, storage objects, or vendor firmware features.

## Risks
This is a legacy, pointer-heavy ABI with 32-bit and native pass-through variants sharing an ioctl number. Topology and event records have fixed sizes, so bounds and compat handling are critical. Software transfer operations can affect firmware.

## Test and Build Signals
Build signals include I2O management utilities compiling. Runtime signals include controller enumeration, valid HRT/LCT reads, parameter get/set responses, event queue delivery, pass-through command completion, and safe errors for unsupported hardware.
