# Research: sources/linux/drivers/scsi/bnx2i/57xx_iscsi_constants.h

## Purpose
Defines firmware-facing numeric constants for the QLogic/Broadcom 57xx iSCSI hardware-software interface. These values classify iSCSI work requests, kernel work queue requests, kernel completion queue events, firmware completion statuses, page-size encodings, doorbell structure sizes, and basic iSCSI PDU geometry.

## Important APIs/Data Structures
This header exports only macros. Important groups are request opcodes such as `ISCSI_OPCODE_CLEANUP_REQUEST`, response opcodes such as `ISCSI_OPCODE_CLEANUP_RESPONSE` and `ISCSI_OPCODE_NOPOUT_LOCAL_COMPLETION`, task-type encodings `ISCSI_TASK_TYPE_READ/WRITE/MPATH`, KWQE opcodes for init/offload/update/destroy, KCQE opcodes for offload/update/destroy/init/errors/fastpath events, completion status codes for firmware and protocol errors, doorbell sizes `ISCSI_SQ_DB_SIZE`, `ISCSI_RQ_DB_SIZE`, `ISCSI_CQ_DB_SIZE`, page-size codes, and PDU sizes for headers and digests.

## Control Flow
There is no executable control flow. At runtime these constants are embedded in WQEs, KCQE dispatch switches, firmware initialization messages, error masks, completion-status classification, and queue/page-table setup. `bnx2i_hwi.c` uses the opcode constants to submit init/offload/update/destroy requests and dispatch completion events; it uses status constants to decide whether to mark adapter init failed, retry/recover a connection, or log a warning.

## Dependencies
The file is guarded by `__57XX_ISCSI_CONSTANTS_H_` and is included by `bnx2i.h`, which also includes the HSI structure header. It depends on firmware ABI stability rather than Linux APIs.

## Integration Points
The constants are consumed throughout the bnx2i driver, especially `bnx2i_hwi.c`. They must match the field layouts in `57xx_iscsi_hsi.h` and the firmware implementation in CNIC-capable NetXtreme II adapters. Kconfig/Makefile build the driver as `bnx2i.o`, making this header part of the module's compile-time ABI.

## Risks
Changing any value can silently corrupt the firmware protocol because many values are placed directly on hardware queues. Several completion statuses are used as bit positions in a 64-bit error mask, so values outside the expected range or reused numbers can break warning-vs-recovery policy. Typographical inconsistency in the `ISCI_` TCP-error prefix is part of the existing ABI usage and should not be casually renamed without updating all users.

## Test/Build Signals
Build coverage comes from compiling `bnx2i_hwi.c` and `bnx2i_init.c`. Runtime signals include successful firmware iSCSI init KCQE, connection offload/update/destroy completions with expected opcodes, command cleanup response handling, TCP/iSCSI error reporting, and correct interpretation of page size and doorbell offsets on both 570x and 57710-family devices.
