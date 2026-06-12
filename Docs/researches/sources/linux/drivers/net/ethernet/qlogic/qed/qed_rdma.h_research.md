# Research: sources/linux/drivers/net/ethernet/qlogic/qed/qed_rdma.h

## Purpose
`qed_rdma.h` defines common RDMA constants, resource bitmaps, RDMA per-function state, queue-pair state, and public internal helpers used by QED RDMA, RoCE, and iWARP code.

## Important APIs/Data Structures
- Constants define limits for PKEYs, WQEs, SRQs, CQs, MRs, page sizes, ACK delay, MR size, SGE capacity, and XRC domains.
- `enum qed_rdma_toggle_bit` represents CQ create/resize toggle state.
- `struct qed_bmap` wraps a bitmap, maximum count, and display name.
- `struct qed_rdma_info` owns all RDMA resource bitmaps, callbacks, device/port descriptors, counts, protocol, queue-zone ranges, iWARP state, and active flag.
- `struct qed_rdma_qp` stores QP identity, handles, state, type, access permissions, addressing, CQ/SQ/RQ/SRQ parameters, requester/responder resources, MACs, and iWARP endpoint state.
- `qed_rdma_is_xrc_qp()` identifies XRC initiator/target QPs.

## Control Flow
The header provides build-gated declarations for RDMA setup helpers when `CONFIG_QED_RDMA` is enabled and no-op or `-EINVAL` stubs when disabled. Other function declarations expose bitmap helpers, MAC conversion, and QP allocation-state checks.

## Dependencies
It depends on Linux type/bit/list/spinlock helpers, public QED and RDMA interface headers, QED device APIs, HSI definitions, and the iWARP/RoCE internal headers.

## Integration Points
`qed_rdma.c` implements the common functions declared here. `qed_roce.c` uses `struct qed_rdma_qp`, resource bitmaps, `qed_rdma_set_fw_mac()`, and `qed_rdma_allocated_qps()`. iWARP code is integrated through the embedded `struct qed_iwarp_info` and included iWARP header.

## Risks
`struct qed_rdma_qp` is a shared contract across common RDMA and protocol-specific code; adding fields or changing semantics can affect RoCE and iWARP state transitions. Disabled stubs allow core builds but callers must check failures. Constants are firmware-facing limits and should not be changed without matching HSI/firmware behavior.

## Test/Build Signals
Compile with `CONFIG_QED_RDMA` enabled and disabled. Runtime validation is indirect through RDMA ops: bitmap allocation/free leak checks, QP state transitions, RoCE/iWARP setup, and correct handling of XRC QPs.
