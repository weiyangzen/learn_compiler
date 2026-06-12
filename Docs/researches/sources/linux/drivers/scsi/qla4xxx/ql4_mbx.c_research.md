# Research: sources/linux/drivers/scsi/qla4xxx/ql4_mbx.c

## Purpose
`ql4_mbx.c` implements the qla4xxx mailbox command layer and a large set of firmware command wrappers. It submits synchronous mailbox commands, supports polling and interrupt-driven completion, initializes firmware control blocks, reads firmware state and version information, manages DDB entries, performs flash/NVRAM/CHAP/ACB operations, issues task-management commands, and handles 83xx/84xx IDC and port configuration commands.

## Important APIs/Data Structures
Core APIs are `qla4xxx_queue_mbox_cmd()`, `qla4xxx_process_mbox_intr()`, and `qla4xxx_mailbox_command()`. Firmware initialization and state APIs include `qla4xxx_get_ifcb()`, `qla4xxx_update_local_ifcb()`, `qla4xxx_initialize_fw_cb()`, `qla4xxx_get_dhcp_ip_address()`, `qla4xxx_get_firmware_state()`, `qla4xxx_get_firmware_status()`, and `qla4xxx_about_firmware()`.

DDB/session APIs include `qla4xxx_get_fwddb_entry()`, `qla4xxx_conn_open()`, `qla4xxx_set_ddb_entry()`, `qla4xxx_session_logout_ddb()`, `qla4xxx_get_default_ddb()`, `qla4xxx_req_ddb_entry()`, `qla4xxx_clear_ddb_entry()`, `qla4xxx_set_param_ddbentry()`, and `qla4xxx_conn_close_sess_logout()`. Storage/config APIs include `qla4xxx_get_flash()`, `qla4xxx_set_flash()`, `qla4xxx_bootdb_by_index()`, `qla4xxx_flashdb_by_index()`, `qla4xxx_get_chap()`, `qla4xxx_set_chap()`, `qla4xxx_get_chap_index()`, `qla4xxx_get_acb()`, `qla4xxx_set_acb()`, `qla4xxx_get_nvram()`, `qla4xxx_set_nvram()`, and `qla4xxx_restore_factory_defaults()`.

Important data structures include mailbox arrays of `MBOX_REG_COUNT`, `struct addr_ctrl_blk`, `struct dev_db_entry`, `struct about_fw_info`, `struct crash_record`, `struct conn_event_log_entry`, `struct ql4_chap_table`, and host caches such as `ha->ip_config`, `ha->fw_info`, `ha->chap_list`, `ha->saved_acb`, and `ha->idc_info`.

## Control Flow
`qla4xxx_mailbox_command()` serializes access with `ha->mbox_sem` and `AF_MBOX_COMMAND`, rejects commands during removal, permanent PCI failure, firmware recovery, or failed 80xx device state, queues mailbox registers through `ha->isp_ops->queue_mailbox_command()`, then waits either by polling `process_mailbox_interrupt()` or by waiting on `mbx_intr_comp`. It checks `AF_MBOX_COMMAND_DONE`, copies status registers, maps command-complete and intermediate-complete to success, schedules adapter reset on timeout, and clears mailbox state on exit.

Firmware initialization first gets the current initialize firmware control block, overwrites queue DMA addresses, queue lengths, shadow register address, and required firmware options, sends the updated control block with `MBOX_CMD_INITIALIZE_FIRMWARE`, then reads it back into local host state. DDB setup builds firmware DDB records from libiscsi session and connection parameters, optionally creates or reuses CHAP flash entries, and writes the DDB entry before opening the connection.

Flash and NVRAM wrappers build mailbox commands around DMA buffers. CHAP lookup scans the cached CHAP table under `chap_sem`, reuses matching entries, or writes a new entry into the per-port flash region. 83xx/84xx IDC helpers post acknowledgements, extend IDC timeouts, disable/restore ACBs, and get or set port configuration through mailbox commands.

## Dependencies
This file depends on Linux ctype helpers, qla4xxx driver definitions, firmware constants, version string definitions, DMA coherent and pool allocation, mutexes, completions, spinlocks, PCI/AER state, libiscsi session and connection structures, socket address structures, flash layout values, and chip-specific helper functions for 82xx/83xx direct register access. It depends on `ql4_isr.c` to complete mailbox commands from interrupts and on `ql4_iocb.c`/other paths for ping and management-event consumption.

## Integration Points
`ql4_init.c` calls firmware, flash, minidump, system-info, and DDB mailbox wrappers during adapter startup. `ql4_isr.c` updates mailbox completion state and handles AENs that complete or trigger mailbox-dependent work. User management paths use flash, CHAP, NVRAM, factory-default, ping, and port-configuration wrappers. SCSI error handlers use abort, LUN reset, and target reset mailbox commands.

## Risks
Mailbox serialization and timeout handling are high risk. Losing `AF_MBOX_COMMAND_DONE`, using the wrong polling mode, or switching interrupts before mailbox interrupts are enabled can hang initialization. Many wrappers use DMA buffers whose length and endian conversion must match firmware. CHAP writes update both flash and a local cache; failed writes or invalid secret lengths can leave caller-visible authentication state inconsistent. `qla4xxx_set_param_ddbentry()` mixes socket, iSCSI, CHAP, and firmware DDB state, so IPv4/IPv6 option bits and byte-unit conversions must be preserved. Timeout recovery schedules resets and may also disable pause transmit on 80xx hardware, so false timeouts are disruptive.

## Test/Build Signals
Build signals include matching prototypes and firmware structures. Runtime signals include successful mailbox command completion in both polling and interrupt modes, firmware initialization, firmware version/status reads, stable IOCB high-water values, DDB read/set/open/logout operations, CHAP get/set/index lookup, flash DDB and boot DDB reads, NVRAM get/set, ACB disable/restore on 84xx, IDC ACK handling, and reset scheduling on deliberate mailbox timeout paths.
