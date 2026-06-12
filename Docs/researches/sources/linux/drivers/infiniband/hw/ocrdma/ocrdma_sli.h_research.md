# Research: sources/linux/drivers/infiniband/hw/ocrdma/ocrdma_sli.h

## Purpose
`ocrdma_sli.h` defines the OCRDMA SLI firmware interface. It is a wire-format contract for command opcodes, subsystem IDs, queue and doorbell bit fields, mailbox entries, completion entries, async events, QP/SRQ/CQ/MR/AH command payloads, RDMA stats payloads, controller attributes, and DCBX configuration. Implementation files use these definitions to encode commands and decode firmware responses.

## Important APIs and Data Structures
- Command namespaces: `OCRDMA_SUBSYS_ROCE`, `OCRDMA_SUBSYS_COMMON`, and `OCRDMA_SUBSYS_DCBX`, with opcodes for query config, PD allocation, AH table, QP/SRQ/CQ/EQ/MQ lifecycle, memory key operations, stats, firmware version/config, PHY details, controller attributes, and DCBX config.
- Queue and doorbell constants: `OCRDMA_DB_*` offsets and shifts, `OCRDMA_EQ_LEN`, `OCRDMA_MQ_CQ_LEN`, `OCRDMA_MQ_LEN`, CQ/EQ/MQ ID masks, page-size constants, queue page counts, and CQ/WQE sizing constants.
- Mailbox structures: `struct ocrdma_mbx_hdr`, `struct ocrdma_mbx_rsp`, `struct ocrdma_mqe_hdr`, `struct ocrdma_mqe_sge`, `struct ocrdma_mqe_emb_cmd`, and `struct ocrdma_mqe`.
- Event/completion structures: `struct ocrdma_eqe`, `struct ocrdma_mcqe`, async event CQE variants, `enum OCRDMA_CQE_STATUS`, and `struct ocrdma_cqe`.
- Resource command structures: create/delete EQ, CQ, MQ, QP, SRQ, PD range, lkey, NSMR registration, AH table, multicast attach/detach, and modify/query variants.
- Work queue data structures: `struct ocrdma_sge`, `struct ocrdma_hdr_wqe`, `struct ocrdma_ewqe_ud_hdr`, `struct ocrdma_ewqe_fr`, Ethernet/GRH/AH layouts, WQE opcodes, and QP state/flag enums.
- Stats and management structures: `struct ocrdma_rdma_stats_req`, `struct ocrdma_rdma_stats_resp`, resource/doorbell/WQE/TX/RX/error/debug stats blocks, controller attributes, and DCBX app/PFC state.

## Control Flow
- The header itself has no executable flow, but it defines the state machine and data layout used by the driver.
- Initialization flow in `ocrdma_hw.c` uses common subsystem structures for EQ/MQ/CQ creation, firmware config/version, PHY details, and controller attributes, then uses RoCE subsystem structures for AH table and later RDMA resources.
- Mailbox submission code writes `struct ocrdma_mqe` entries and interprets `struct ocrdma_mcqe` completions using the masks in this header.
- Interrupt flow decodes `struct ocrdma_eqe` to find CQ IDs, then CQ handlers parse normal CQEs or mailbox/async CQEs using these definitions.
- Stats flow uses `struct ocrdma_rdma_stats_req` and `struct ocrdma_rdma_stats_resp`, then `ocrdma_stats.c` formats selected fields for debugfs and PMA counters.

## Dependencies
- This file relies on kernel types and macros such as `u8`, `u16`, `u32`, `u64`, `BIT()`, `__be16`, `__be32`, and `__packed` being available from the including context.
- It is included by `ocrdma_hw.h`, which is then included by hardware and stats modules.
- It is tightly coupled to firmware ABI values; constants and structure packing must match the hardware/firmware interface rather than normal kernel-internal style alone.

## Integration Points
- `ocrdma_hw.c` is the primary encoder/decoder for most structures in this header.
- `ocrdma_stats.c` consumes the RDMA stats response blocks and async/CQE error enums for debugfs driver statistics.
- `ocrdma_hw.h` exposes `enum ocrdma_qp_state` and mailbox-related types to verbs-facing code.
- RDMA core integration depends indirectly on this header because IB QP/CQ/SRQ/MR requests are translated into these firmware command structures.

## Risks
- Bit-field masks and shifts are hand-coded. A one-bit mistake can create silent firmware misconfiguration, wrong queue IDs, invalid page sizes, or incorrect event interpretation.
- Many structures are shared with firmware and some are `__packed`; padding, alignment, and endian conversion must be handled carefully in implementation code.
- The header contains similarly named request/response fields and some historical typos, so maintainers need to avoid “cleanup” that changes ABI-visible layout.
- Size constants constrain dynamic resource creation. For example, CQ/QP/SRQ page limits and `MAX_OCRDMA_NSMR_PBL` directly shape allocation and registration loops.
- Some constants reference symbols not defined in this file, such as `OCRDMA_MIN_HQ_PAGE_SIZE`, so build coverage relies on broader include context or dead-code avoidance.

## Test and Build Signals
- Build signals include successful compilation of all structure users and no packed-struct or missing-symbol regressions.
- Hardware bring-up validates common opcodes and mailbox layouts through EQ/MQ/CQ creation, firmware queries, and PHY/controller queries.
- Verbs resource testing validates RoCE opcodes and payloads through PD, CQ, QP, SRQ, lkey, MR, and AH table operations.
- Stats/debugfs testing validates `struct ocrdma_rdma_stats_resp` layout by checking reasonable RX/TX/resource/error counter output after a stats mailbox command.
