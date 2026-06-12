# Research: sources/linux/drivers/infiniband/hw/efa/efa_io_defs.h

## Purpose
This header defines the EFA data-path descriptor ABI: send and receive WQEs, RDMA request payloads, fast MR operations, completion descriptors, queue/opcode enums, completion status values, and bit masks. It is the shared layout contract between the driver/userspace queue builders and the device data path.

## Important APIs/Data Structures
- `enum efa_io_send_op_type` defines send, RDMA read/write, fast registration, and fast invalidation operations.
- `enum efa_io_comp_status` defines successful, local, remote, RNR, unreachable, and peer-status completion codes.
- `struct efa_io_tx_meta_desc`, `struct efa_io_tx_buf_desc`, and `struct efa_io_tx_wqe` describe transmit metadata plus SGL, inline, RDMA, fast-reg, or invalidate payloads.
- `struct efa_io_rx_desc` describes receive queue buffer descriptors.
- `struct efa_io_cdesc_common`, `struct efa_io_tx_cdesc`, `struct efa_io_rx_cdesc`, and `struct efa_io_rx_cdesc_ex` describe completion entries, including optional immediate data and source address data.
- Mask definitions provide field extraction/packing for descriptor control bytes and completion flags.

## Control Flow
The file has no executable flow. Its structures are written by send/receive queue producers and read by completion consumers. `efa_verbs.c` uses the completion descriptor sizes when validating CQ creation input; other queue construction paths depend on these exact layouts.

## Dependencies
- Depends on kernel bit macros such as `BIT()` and `GENMASK()` through included kernel context.
- Used by EFA verbs and userspace ABI handling for CQ entry sizing and source address support.
- Complements admin command structures that create QPs and CQs capable of consuming these descriptors.

## Integration Points
- `efa_verbs.c` validates CQ entry sizes against `struct efa_io_rx_cdesc` and `struct efa_io_rx_cdesc_ex`.
- QP creation passes queue ring sizes to firmware; those rings are populated with layouts defined here.
- Completion polling code outside this listed set must decode the descriptor fields according to this header.

## Risks
- Any layout, alignment, or field-size change is an ABI change with device and userspace implications.
- Completion status mappings must remain synchronized with RDMA-core reporting code; unmapped statuses can hide useful failure detail.
- Extended RX completions use a union for RDMA-write high length and source address, so feature flags must ensure the right interpretation.

## Test/Build Signals
- Compile-time checks occur when code takes `sizeof()` these structs or references masks.
- Runtime validation comes from successful CQ creation with accepted entry sizes and correct completion decoding under send, receive, RDMA, and immediate-data workloads.
