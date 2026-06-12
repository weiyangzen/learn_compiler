# Research: sources/linux/drivers/infiniband/hw/qedr/qedr_roce_cm.h

## Purpose
`qedr_roce_cm.h` declares the qedr RoCE GSI/CM helper interface and constants used to route management datagram traffic through the LL2-backed GSI QP path.

## Important APIs/Data Structures
- Limits: `QEDR_GSI_MAX_RECV_WR`, `QEDR_GSI_MAX_SEND_WR`, and `QEDR_GSI_MAX_RECV_SGE` define GSI queue bounds; receive SGE is limited to one by LL2 firmware.
- RoCE v2 UDP source port: `QEDR_ROCE_V2_UDP_SPORT`.
- Inline helper: `qedr_get_ipv4_from_gid` extracts the IPv4 address from bytes 12-15 of an IPv4-mapped GID.
- Declared functions: `qedr_gsi_poll_cq`, `qedr_gsi_post_recv`, `qedr_gsi_post_send`, `qedr_create_gsi_qp`, `qedr_store_gsi_qp_cq`, `qedr_destroy_gsi_qp`, and `qedr_inc_sw_gsi_cons`.

## Control Flow
The header has no standalone runtime control flow except the inline IPv4 extraction helper. It constrains the control flow in `qedr_roce_cm.c` by defining maximum queue sizes and the public GSI function surface.

## Dependencies
- Relies on RDMA core declarations for `ib_cq`, `ib_wc`, `ib_qp`, `ib_recv_wr`, `ib_send_wr`, and `ib_qp_init_attr` supplied by includers.
- Relies on qedr private declarations for `struct qedr_dev`, `struct qedr_qp`, and `struct qedr_qp_hwq_info` supplied by `qedr.h`.
- The inline IPv4 helper assumes GID storage is at least 16 bytes and that the desired IPv4 value is represented directly at offset 12.

## Integration Points
- Included by `qedr_roce_cm.c` for definitions and by verbs code that needs to dispatch GSI QP operations.
- Complements `qedr.h` GSI fields such as `gsi_qp`, `gsi_sqcq`, `gsi_rqcq`, `gsi_qp_created`, and `gsi_ll2_handle`.
- Its constants are part of user-visible capability validation when creating QP1.

## Risks
- Changing GSI limits without matching LL2 firmware capabilities or allocation logic can break QP creation or completion accounting.
- `QEDR_ROCE_V2_UDP_SPORT` is zero, so any future source-port hashing policy must update both header construction and tests.
- The IPv4 extraction helper uses an unaligned cast; architectures with strict alignment or endian expectations need careful review.
- Function prototypes must stay synchronized with the general verbs dispatch code and `qedr_roce_cm.c` definitions.

## Test/Build Signals
- Build with `CONFIG_INFINIBAND_QEDR` to validate all prototypes and dependent type declarations.
- GSI QP creation tests should verify the max WR/SGE limits are enforced.
- RoCE v2 IPv4 traffic should validate `qedr_get_ipv4_from_gid` behavior in constructed IP headers.
