# Research: sources/linux/drivers/infiniband/hw/efa/efa_com_cmd.h

## Purpose
This header defines the driver-facing command API for EFA admin operations. It shields verbs and device setup code from raw admin descriptor layouts by providing typed parameter and result structures for queue pairs, completion queues, address handles, memory registration, protection domains, user access regions, attributes, hardware hints, and statistics.

## Important APIs/Data Structures
- `struct efa_com_create_qp_params` and `struct efa_com_create_qp_result` describe QP creation inputs and firmware outputs, including ring sizes, CQ indexes, PD/UAR, queue type, doorbell offsets, LLQ descriptor offset, and sub-CQ indexes.
- `struct efa_com_create_cq_params` and `struct efa_com_create_cq_result` describe CQ DMA backing, sub-CQ geometry, UAR/EQ selection, completion entry size, source-address support, and optional CQ doorbell mapping.
- `struct efa_com_reg_mr_params` supports inline PBLs or externally described PBL chunks via `struct efa_com_ctrl_buff_info`; `struct efa_com_reg_mr_result` returns keys plus interconnect IDs.
- `struct efa_com_get_device_attr_result` aggregates device, queue, network, RDMA, EQ, and link attributes gathered from multiple feature queries.
- `union efa_com_get_stats_result` groups basic, message, RDMA read/write, and network counters.

## Control Flow
The header itself has no executable flow. It defines the contract consumed by `efa_com_cmd.c` and higher layers. Callers populate a parameter structure, call the matching `efa_com_*` helper, and read a result structure on success. Optional fields are represented by flags or validity bits so that callers can branch on device capabilities.

## Dependencies
- Includes `efa_com.h` for `struct efa_com_dev` and admin feature enum visibility.
- Relies on kernel integer types and `dma_addr_t`.
- Matches raw admin ABI types and masks used in `efa_com_cmd.c`.

## Integration Points
- `efa_verbs.c` uses most of the command declarations for user verbs resources.
- `efa_main.c` uses attribute, hardware hint, AENQ, PD/UAR-adjacent, and feature APIs during device initialization.
- The MR interconnect result fields are exported back through an EFA-specific uverbs MR query method.

## Risks
- These structures are an internal ABI between verbs/device code and admin command code; changing field meaning or width requires coordinated updates.
- Bitfield members such as `inline_pbl`, `indirect`, `interrupt_mode_enabled`, and validity flags can be compiler-layout-sensitive if copied externally; they are currently internal-only.
- The header mirrors firmware capabilities; stale max/capability fields can cause userspace to see invalid limits.

## Test/Build Signals
- Compile-time signal is strongest: all EFA files depending on these prototypes must agree on field names and types.
- Runtime signal comes from resource creation success, correct udata responses, MR registration, CQ notification setup, and hardware stats reads.
