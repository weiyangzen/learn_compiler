# Research: sources/linux/drivers/scsi/qla4xxx/ql4_fw.h

## Purpose
`ql4_fw.h` is the firmware and hardware ABI description for the QLogic qla4xxx iSCSI HBA driver. It defines register layouts, mailbox opcodes and statuses, flash/NVRAM offsets, DDB and CHAP constants, IOCB queue entry formats, response formats, firmware information records, statistics records, and minidump template structures. The C files in this subset treat these declarations as the authoritative contract with 40xx, 82xx, 83xx, and 84xx firmware.

## Important APIs/Data Structures
Important register structures include `struct isp_reg` for the 40xx/4022 register window, `struct device_reg_82xx`, `struct device_reg_83xx`, `struct shadow_regs`, `struct port_ctrl_stat_regs`, and `struct host_mem_cfg_regs`. Register helper APIs `set_rmask()` and `clr_rmask()` build masked write values used by interrupt, reset, NVRAM, and firmware-start paths.

Important firmware data structures include `struct addr_ctrl_blk`, `struct dev_db_entry`, `struct flash_sys_info`, `struct about_fw_info`, `struct crash_record`, `struct conn_event_log_entry`, and `struct ql4_chap_table`. Important IOCB structures include `struct qla4_header`, `struct queue_entry`, `struct command_t3_entry`, `struct continuation_t1_entry`, `struct qla4_marker_entry`, `struct status_entry`, `struct status_cont_entry`, `struct passthru0`, `struct passthru_status`, `struct mbox_cmd_iocb`, `struct mbox_status_iocb`, and `struct response`.

The file also defines mailbox opcodes such as `MBOX_CMD_INITIALIZE_FIRMWARE`, `MBOX_CMD_GET_FW_STATE`, `MBOX_CMD_GET_DATABASE_ENTRY`, `MBOX_CMD_CONN_OPEN`, `MBOX_CMD_READ_FLASH`, `MBOX_CMD_WRITE_FLASH`, `MBOX_CMD_GET_NVRAM`, `MBOX_CMD_SET_NVRAM`, `MBOX_CMD_MINIDUMP`, and 83xx IDC/port configuration commands. Completion and async-event constants such as `MBOX_STS_COMMAND_COMPLETE`, `MBOX_ASTS_DATABASE_CHANGED`, `MBOX_ASTS_LINK_UP`, and `MBOX_ASTS_SYSTEM_ERROR` drive mailbox and ISR dispatch.

## Control Flow
This header has no runtime control flow beyond `set_rmask()` and `clr_rmask()`. Its definitions shape control flow elsewhere: initialization writes `CSR_BOOT_ENABLE`, mailbox code submits `MBOX_CMD_*` values and checks `MBOX_STS_*`, IOCB submission fills `ET_COMMAND`, `ET_MARKER`, `ET_PASSTHRU0`, and `ET_MBOX_CMD` entries, and interrupt handling dispatches response queue entries by `entryType` and AENs by mailbox status.

## Dependencies
The header depends on kernel fixed-width and endian types such as `__le16`, `__le32`, `uint32_t`, and bit macros such as `BIT_0`. It is normally included through `ql4_def.h` or directly by driver C files. It assumes the broader qla4xxx driver provides chip predicates and host state, while this file provides the wire and MMIO layouts they interpret.

## Integration Points
`ql4_init.c` uses register, firmware state, flash system-info, minidump, and DDB constants. `ql4_iocb.c` uses IOCB command, continuation, marker, passthrough, and data-segment structures. `ql4_isr.c` consumes status entries, passthrough statuses, mailbox-status IOCBs, response signatures, and AEN values. `ql4_mbx.c` uses mailbox opcodes, firmware control blocks, DDB entries, CHAP tables, ACB records, and flash offsets. `ql4_nvram.c` uses semaphore masks and NVRAM-related register helpers indirectly through macros.

## Risks
The main risk is ABI drift: structure packing, field sizes, endian annotations, and constants must match firmware exactly. Small changes to queue entry sizes, mailbox register counts, flash offsets, DDB cookies, or response status values can corrupt DMA exchanges or make the driver misinterpret firmware events. Another risk is chip-family confusion, because many constants are valid only for 40xx, 82xx, or 83xx paths. Changes here need special care around bit masks that use write-one-with-mask semantics through `set_rmask()` and `clr_rmask()`.

## Test/Build Signals
Build signals are mostly compile-time: every C file that includes the driver definitions must still compile with unchanged structure names, constants, and field offsets. Runtime signals would include successful adapter initialization, firmware mailbox commands, link AEN handling, SCSI I/O completion, flash/NVRAM access, CHAP table access, and minidump collection. There are no standalone unit tests in this file.
