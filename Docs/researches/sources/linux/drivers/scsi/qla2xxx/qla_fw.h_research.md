# Research: sources/linux/drivers/scsi/qla2xxx/qla_fw.h

## Purpose

`qla_fw.h` defines firmware-facing constants and packed structures for qla2xxx adapters, especially ISP24xx and later. It is the central firmware ABI header for NVRAM/init control blocks, port databases, request/response IOCBs, ELS/CT/pass-through formats, virtual port control, register layouts, flash offsets, mailbox/status codes, and trace-control constants.

## Important APIs/Data Structures

- Firmware option bits such as `FO1_ENABLE_PUREX`, `FO2_ENABLE_SEL_CLASS2`, and `FO3_NO_ABTS_ON_LINKDOWN`.
- Port/NVRAM/init data: `port_database_24xx`, `get_name_list_extended`, `get_name_list`, `vp_database_24xx`, `nvram_24xx`, and `init_cb_24xx`.
- SCSI request IOCBs: `cmd_bidir`, `cmd_type_6`, `cmd_type_7`, and `cmd_type_crc_2`, with control flags for read/write, DIF, additional parameter blocks, and EDIF (`CF_EN_EDIF`, `CF_NEW_SA`).
- Completion and management entries: `sts_entry_24xx`, `mrk_entry_24xx`, `ct_entry_24xx`, `purex_entry_24xx`, `els_entry_24xx`, `els_sts_entry_24xx`, `mbx_entry_24xx`, `logio_entry_24xx`, `tsk_mgmt_entry`, `abort_entry_24xx`, and `abts_entry_24xx`.
- Hardware/register definitions: `device_reg_24xx`, flash address constants, GPIO/interrupt/HCCR bit definitions, RISC semaphore constants, trace-control constants, and MID/NPIV structures.

## Control Flow

This header does not run logic, but it shapes almost every firmware interaction. Queue builders allocate an IOCB, set `entry_type`, control flags, handles, N_PORT IDs, DSDs, and byte counts according to these layouts. Interrupt/completion paths cast response entries to the matching structs and decode completion status, state flags, residuals, exchange IDs, EDIF SA indexes, or ELS/ABTS metadata. Initialization paths copy NVRAM fields into initialization control blocks and program queue addresses. Flash/register paths use the offset and bit definitions to access hardware windows and firmware regions.

## Dependencies

The header includes NVMe/NVMe-FC definitions for NVMe response payloads and includes `qla_dsd.h` for embedded descriptor definitions. It depends on qla global types and constants supplied by surrounding qla headers, such as `WWN_SIZE`, `MAX_CMDSZ`, and queue entry sizes.

## Integration Points

Implementation files across qla2xxx use these structures when talking to firmware: SCSI start paths build `cmd_type_7` or `cmd_type_6`; EDIF uses `cmd_type_6`, `sts_entry_24xx.edif_sa_index`, `purex_entry_24xx`, and `els_entry_24xx`; mailbox and discovery paths use port database and login/logout IOCBs; virtual-port code uses VP control/report entries; flash and firmware dump code uses register and flash layout definitions.

## Risks

These layouts are firmware ABI. Incorrect packing, endian conversion, field reuse, or bit definitions can cause firmware command rejection, data corruption, lost completions, or adapter resets. Several fields intentionally share unions, such as status payloads and EDIF/NVMe fields, so consumers must decode them only for the active entry type/status. Many numeric constants are hardware-generation specific; using them on unsupported adapters can break initialization or diagnostics.

## Test/Build Signals

Build coverage is broad because most qla2xxx source files include this header directly or indirectly. Runtime signals include adapter initialization, port discovery/login, SCSI I/O, NVMe-FC status handling, ELS/CT pass-through, abort/task management, virtual-port creation, flash/NVRAM reads, and EDIF flows. Firmware mailbox and IOCB completion status logs are the strongest indicators of ABI mismatches.
