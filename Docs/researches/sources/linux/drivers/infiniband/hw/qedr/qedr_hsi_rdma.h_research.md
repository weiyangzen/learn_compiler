# Research: sources/linux/drivers/infiniband/hw/qedr/qedr_hsi_rdma.h

## Purpose
`qedr_hsi_rdma.h` defines the qedr host/software interface layouts for RDMA firmware queues, completion entries, doorbell payloads, WQEs, DIF metadata, and associated bitfield masks/shifts. It is the low-level binary contract between qedr software and QED RDMA hardware/firmware.

## Important APIs/Data Structures
- Completion formats: `struct rdma_cnqe`, `struct rdma_cqe_responder`, `struct rdma_cqe_requester`, `struct rdma_cqe_common`, `union rdma_cqe`, `enum rdma_cqe_requester_status_enum`, `enum rdma_cqe_responder_status_enum`, and `enum rdma_cqe_type`.
- SGE and queue formats: `struct rdma_sq_sge`, `struct rdma_rq_sge`, `struct rdma_srq_wqe_header`, `struct rdma_srq_sge`, and `union rdma_srq_elm`.
- Doorbell/PWM formats: `struct rdma_pwm_flags_data`, `struct rdma_pwm_val16_data`, `union rdma_pwm_val16_data_union`, and `struct rdma_pwm_val32_data`.
- DIF support: `enum rdma_dif_block_size`, `enum rdma_dif_crc_seed`, `struct rdma_dif_error_result`, `enum rdma_dif_io_direction_flg`, and `struct rdma_dif_params`.
- WQE layouts include atomic, bind, read, write, send, invalidate, and related multi-part request formats, each paired with masks and shifts for packed flag fields.

## Control Flow
This header contains no executable control flow beyond compile-time struct layout and macro expansion. Runtime code in verbs and CQ handling reads/writes these layouts, packs flags using masks/shifts, and interprets completion status/type fields.

## Dependencies
- Depends on fixed-width Linux integer types and QED/RDMA constants supplied by includers.
- `qedr.h` includes this file to derive queue element sizes, CQE sizes, response flag constants, and doorbell unions.
- The general verbs implementation and RoCE GSI path use these structures indirectly through `qedr_qp_hwq_info`, `qedr_cq`, and WQE/CQE parsing.

## Integration Points
- `main.c` computes CNQ/CQ sizing using `union rdma_cqe` through `qedr.h`.
- CQ polling code interprets `union rdma_cqe` and maps requester/responder status enums into ib_core work-completion status.
- Posting code builds SQ/RQ/SRQ WQEs from these layouts, and doorbell code uses the PWM structures embedded in `union db_prod32` and `union db_prod64`.
- Firmware ABI compatibility depends on these field names, sizes, endian annotations, and bit definitions remaining synchronized with QED firmware.

## Risks
- Any layout, packing, or bitfield-mask change can break hardware communication even if C compilation succeeds.
- Status enum mappings must stay synchronized with CQ polling; unknown or repurposed firmware status values can be reported incorrectly to ib_core.
- Multi-part WQE formats are easy to misuse because flags and payload fields span several structures.
- Endianness is implicit in many packed fields, so callers must apply the correct CPU-to-little-endian conversions.

## Test/Build Signals
- Build signal: `sizeof`-based queue limit formulas and users of named masks catch missing or renamed fields.
- Hardware smoke tests should create QPs/CQs, post each supported opcode class, and verify firmware accepts WQEs and returns parseable CQEs.
- Error-injection or stress tests should cover responder/requester error statuses, CQ toggle handling, and DIF error reporting if supported.
