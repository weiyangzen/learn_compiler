# Research: sources/linux/drivers/scsi/mvme147.h

## Purpose
Provides minimal declarations and queue-depth constants for the MVME147 built-in SCSI driver.

## Important APIs/Data Structures
Declares legacy functions `mvme147_detect` and `mvme147_release`, and defines default `CMD_PER_LUN` as 2 and `CAN_QUEUE` as 16 when not already defined.

## Control Flow
This header has no executable flow. It only guards declarations and compile-time constants used by the MVME147 SCSI host template.

## Dependencies
Includes `linux/types.h` and refers to `struct scsi_host_template` and `struct Scsi_Host`, which must be declared by users including SCSI host headers.

## Integration Points
Included by `mvme147.c` for queue sizing. The detect/release prototypes appear to be legacy interfaces retained for compatibility with older driver structure, while the current source uses module init/exit.

## Risks
The include guard uses `#ifndef MVME147_H` without a matching `#define MVME147_H`, so repeated inclusion would not be suppressed by this header alone. The prototypes may be stale if no implementation exists in the current driver body.

## Test/Build Signals
Build should confirm no duplicate include side effects occur in current users and that `CAN_QUEUE`/`CMD_PER_LUN` feed the SCSI host template as intended. Header hygiene tests would catch the missing guard define if the file becomes widely included.
