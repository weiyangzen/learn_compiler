# Research: sources/linux/drivers/scsi/qla4xxx/ql4_glbl.h

## Purpose
`ql4_glbl.h` is the cross-file function declaration hub for the qla4xxx driver. It exposes initialization, mailbox, IOCB, interrupt, NVRAM, DDB/session, flash, CHAP, BSG, minidump, sysfs, and 82xx/83xx helper functions so the driver modules can call each other without local prototypes.

## Important APIs/Data Structures
This header does not define data structures except for the forward declaration of `struct iscsi_cls_conn`; it primarily declares APIs operating on `struct scsi_qla_host`, `struct ddb_entry`, `struct srb`, `struct iscsi_cls_session`, `struct iscsi_task`, `struct bsg_job`, and firmware/DMA records such as `struct dev_db_entry` and `struct addr_ctrl_blk`.

Key API groups are adapter lifecycle (`qla4xxx_initialize_adapter`, `qla4xxx_start_firmware`, `qla4xxx_init_rings`, `qla4xxx_hw_reset`, `qla4xxx_soft_reset`), mailbox command wrappers (`qla4xxx_mailbox_command`, `qla4xxx_get_firmware_state`, `qla4xxx_get_fwddb_entry`, `qla4xxx_set_ddb_entry`, `qla4xxx_get_flash`, `qla4xxx_set_flash`, `qla4xxx_get_nvram`, `qla4xxx_set_nvram`), I/O paths (`qla4xxx_send_command_to_isp`, `qla4xxx_send_marker_iocb`, `qla4xxx_send_passthru0`, `qla4xxx_ping_iocb`), interrupt paths (`qla4xxx_intr_handler`, `qla4_82xx_intr_handler`, `qla4_8xxx_msix_rsp_q`, `qla4xxx_process_response_queue`, `qla4xxx_process_aen`), and session/DDB management (`qla4xxx_build_ddb_list`, `qla4xxx_ddb_change`, `qla4xxx_flash_ddb_change`, `qla4xxx_login_flash_ddb`).

## Control Flow
The header has no direct control flow. It documents the callable surface used by the rest of the driver. The shape of the declarations shows the major control paths: probe/reset calls initialize PCI, firmware, queues, and DDB lists; SCSI submission calls IOCB builders; interrupts call response and mailbox decoders; DPC work calls AEN, relogin, and reset handlers; management paths call flash, NVRAM, CHAP, and BSG routines.

## Dependencies
The declarations depend on driver types from `ql4_def.h`, firmware types from `ql4_fw.h`, kernel SCSI/iSCSI types, DMA types, IRQ return types, and BSG job types. Because this is a global header, any signature mismatch between declarations and definitions in files such as `ql4_init.c`, `ql4_iocb.c`, `ql4_isr.c`, `ql4_mbx.c`, and `ql4_nvram.c` is caught at build time.

## Integration Points
All listed C files include this header. `ql4_init.c` consumes mailbox, NVRAM, interrupt, and DDB APIs while exporting initialization and DDB state functions. `ql4_iocb.c` exports command, marker, passthrough, and ping IOCB functions. `ql4_isr.c` exports interrupt handlers, response processing, and AEN processing. `ql4_mbx.c` exports most firmware command wrappers. `ql4_nvram.c` exports raw NVRAM reads and semaphore helpers used during initialization and flash/NVRAM locking.

## Risks
The main risk is stale or duplicated prototypes. This file contains repeated declarations for `qla4xxx_intr_handler`, and it also declares many functions that are implemented outside this subset, so signature changes must be synchronized across the full driver even though this work item is scoped to the listed files. Because many prototypes return `int` with driver-specific `QLA_SUCCESS` or `QLA_ERROR`, callers must not assume normal negative errno conventions unless a specific function documents that behavior.

## Test/Build Signals
The strongest signal is a clean kernel build for the qla4xxx driver, which validates declaration/definition consistency. Runtime signals include successful initialization, interrupts, mailbox operations, DDB login/logout, and user-visible iSCSI management paths. There are no direct runtime tests for this header.
