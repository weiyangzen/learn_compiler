# Research: sources/linux/drivers/infiniband/hw/cxgb4/t4fw_ri_api.h

## Purpose
`t4fw_ri_api.h` defines the Chelsio firmware RDMA/iWARP work-request ABI: RI opcodes, flags, MPA/QP capabilities, data segment formats, TPTE memory translation layout, resource management WRs, RDMA send/write/read/receive/register/invalidate WRs, and RI init/fini/terminate messages.

## Important APIs/Data Structures
- Enums `fw_ri_wr_opcode`, `fw_ri_wr_flags`, `fw_ri_mpa_attrs`, `fw_ri_qp_caps`, `fw_ri_addr_type`, `fw_ri_mem_perms`, and `fw_ri_stag_type` define firmware-visible protocol values.
- Data payload structures include `fw_ri_immd`, `fw_ri_isgl`, `fw_ri_dsgl`, `fw_ri_sge`, and `fw_ri_dsge_pair`.
- `struct fw_ri_tpte` plus `FW_RI_TPTE_*` macros describe memory translation/protection entries.
- `struct fw_ri_res_wr` and `struct fw_ri_res` describe SQ/RQ/CQ/SRQ resource create/reset WRs.
- WR structures include `fw_ri_rdma_write_wr`, `fw_ri_send_wr`, `fw_ri_rdma_write_cmpl_wr`, `fw_ri_rdma_read_wr`, `fw_ri_recv_wr`, `fw_ri_bind_mw_wr`, `fw_ri_fr_nsmr_wr`, `fw_ri_fr_nsmr_tpte_wr`, and `fw_ri_inv_lstag_wr`.
- `struct fw_ri_wr` carries RI init, fini, and terminate operations.

## Control Flow
The header has no executable flow, but it dictates the byte layout constructed by implementation code. QP/SRQ creation builds `FW_RI_RES_WR` entries for queue resources. Posting send/write/read/recv/fastreg/local-invalidate fills the corresponding WR structs and data segment descriptors. QP transition to RTS builds `FW_RI_TYPE_INIT`, closing builds `FW_RI_TYPE_FINI`, and error termination builds `FW_RI_TYPE_TERMINATE`.

## Dependencies
It depends on `t4fw_api.h` for base firmware WR opcodes and bitfield conventions. It is consumed by `t4.h`, `qp.c`, MR code, CQ handling, and restrack TPTE decoding. Endianness is explicit through `__be*` fields.

## Integration Points
This header is the shared contract between the Linux driver and Chelsio firmware. `qp.c` directly writes these structures into DMA queues or sk_buffs. `restrack.c` decodes TPTE values using its macros. `t4.h` calculates queue slot limits and maximum inline/SGE depths from these structure sizes.

## Risks
Any layout, size, or bitfield mask drift relative to firmware breaks hardware command interpretation. Flexible-array WRs require callers to compute `len16` and queue wrap carefully. TPTE macros overlap fields across different words; callers must use the matching word and endian conversion. The `FW_RI_WRITE_IMMEDIATE` alias to `FW_RI_RDMA_INIT` is intentional firmware encoding and can be confusing when mapping protocol opcodes.

## Test/Build Signals
Compilation of cxgb4 RDMA code validates field names and structure availability. Firmware interoperability tests are the key signal: QP resource creation, RDMA send/write/read, fast registration with immediate and DSGL PBL modes, local invalidation, RI init/fini, and terminate-message generation. Static checks should watch maximum WR size calculations in `t4.h`.
