# Research: sources/linux/drivers/scsi/bnx2fc/57xx_hsi_bnx2fc.h

## Purpose
`57xx_hsi_bnx2fc.h` defines the little-endian hardware/software interface used by the `bnx2fc` FCoE offload driver to communicate with 57xx firmware. It describes doorbells, kernel work queue entries, kernel completion queue entries, task contexts, FC/FCoE frame metadata, connection database records, hash table rows, CQ elements, unsolicited/error reports, and firmware statistics buffers.

## Important APIs/Data Structures
The file is entirely data layout and bit definitions. Key structures include:

- Doorbell formats: `struct b577xx_doorbell_hdr`, `struct b577xx_doorbell`, `struct b577xx_doorbell_set_prod`, and `struct b577xx_fcoe_rx_doorbell`.
- DMA address pairs and buffers: `struct regpair`, `struct fcoe_bd_ctx`, cached/multiple SGE context unions.
- FC/FCoE frame and response layouts: `struct fcoe_fc_hdr`, `struct fcoe_fcp_rsp_payload`, `union fcoe_comp_flow_info`, `struct fcoe_fc_frame`.
- Firmware work/completion queues: `struct fcoe_kcqe`, `struct fcoe_kwqe_header`, `struct fcoe_kwqe_init*`, `struct fcoe_kwqe_conn_offload*`, `struct fcoe_kwqe_conn_enable_disable`, `struct fcoe_kwqe_conn_destroy`, `struct fcoe_kwqe_stat`, and `union fcoe_kwqe`.
- Per-task context: `struct fcoe_task_ctx_entry` composed of TX-only, TX-write/RX-read, RX-write/TX-read, and RX-only regions.
- Queue elements: `struct fcoe_sqe`, `struct fcoe_xfrqe`, `struct fcoe_confqe`, `struct fcoe_cqe`, `struct fcoe_lcqe`, `struct fcoe_pend_wq_cqe`, `struct fcoe_unsolicited_cqe`.
- Connection and lookup data: `struct fcoe_conn_db`, `struct fcoe_hash_table_entry`, `struct fcoe_t2_hash_table_entry`.
- Statistics and reporting: `struct fcoe_statistics_params`, `struct fcoe_err_report_entry`, `struct fcoe_partial_err_report_entry`.

## Control Flow
There is no executable logic. Runtime flow in the driver is driven by populating these structures, DMA-mapping them, posting KWQEs to CNIC/firmware, ringing doorbells, and decoding KCQ/CQ/task-context completions. Bit fields such as task IDs, toggle bits, VLAN tags, layer code, opcodes, connection IDs, and completion flags encode control decisions consumed by hardware and firmware.

## Dependencies
The header depends on Linux integer types such as `u8`, `u16`, `u32`, and endian-tagged types such as `__le16` and `__le32`, which are supplied by the including kernel headers in `bnx2fc.h`. It also uses `__BIG_ENDIAN`/`__LITTLE_ENDIAN` compile-time layout branches for doorbell and connection database records.

## Integration Points
This header is central to `bnx2fc.h`, `bnx2fc_hwi.c`, `bnx2fc_fcoe.c`, and `bnx2fc_els.c`:

- Firmware initialization uses `fcoe_kwqe_init1/2/3`.
- Session offload/enable/disable/destroy uses the connection KWQE structures and `fcoe_conn_db`.
- Fast-path posting uses SQ, RQ, CQ, XFERQ, CONFQ, LCQ, and doorbell structures.
- Completion handling reads `fcoe_kcqe`, `fcoe_cqe`, unsolicited CQEs, and task-context completion unions.
- Resource setup allocates task context pages, hash table entries, dummy buffers, and statistics buffers matching these layouts.

## Risks
These structures must match firmware exactly. Padding, endianness, field sizes, and bit shifts are critical. The file mixes CPU-order fields in some doorbell structures with little-endian on-wire/DMA fields elsewhere, so writers must use the correct conversion path. Queue toggle-bit and task-ID masks are easy to misuse and can cause lost completions or command corruption. Layout changes require coordinated firmware HSI version handling.

## Test/Build Signals
Build validation comes from compiling all `bnx2fc` objects that include the header. Useful runtime signals include successful firmware init KCQEs, session offload completions, CQ events, SCSI I/O completions, unsolicited ELS handling, and statistics retrieval. There are no standalone unit tests for the layout definitions.
