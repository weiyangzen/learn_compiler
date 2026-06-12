# Research: sources/linux/drivers/infiniband/ulp/isert/ib_isert.h

## Purpose

`ib_isert.h` defines the private data structures, constants, state enums, descriptor layouts, and inline helpers for the iSER target transport implemented in `ib_isert.c`. It adapts iSER/iSCSI headers to RDMA receive/send buffers and target-core command context.

## Important APIs/Data Structures

- Debug macros `isert_dbg`, `isert_warn`, `isert_info`, and `isert_err` depend on the implementation file's `isert_debug_level`.
- Constants define iSER header sizes, RX payload sizing/alignment, QP work request budgets, and supported SG table limits.
- Enums `isert_desc_type` and `iser_conn_state` describe TX descriptor role and target connection state from init through full feature and teardown.
- `struct iser_rx_desc` stores an aligned receive buffer, DMA address, SGE, CQE, and in-use marker; inline helpers compute iSER header, iSCSI header, payload, and CQE owner.
- `struct iser_tx_desc` stores iSER/iSCSI headers, DMA metadata, SGEs, CQE, and send WR.
- `struct isert_cmd` extends each target command with remote STAG/VA values, invalidation rkey, PDU payload DMA, RDMA RW context, SG for immediate data, and completion work.
- `struct isert_conn`, `struct isert_device`, and `struct isert_np` hold connection, HCA/device, and network-portal listener state.

## Control Flow

This header provides inline address calculations used in receive and login paths. RX buffers reserve extra space so the data payload returned by `isert_get_data()` is 512-byte aligned. CQE-to-descriptor helpers let completion callbacks recover their owning RX or TX descriptor. The state enum establishes the progression used by `ib_isert.c`: init, RDMA up, iSCSI-bound, full-feature, terminating, and down.

## Dependencies

The header includes socket address, InfiniBand verbs, RDMA CM, RDMA RW helper, and `<scsi/iser.h>` protocol definitions. It assumes target-core and iscsit structures are visible from `ib_isert.c` before or alongside these declarations.

## Integration Points

- Included by `ib_isert.c` to define all private transport objects.
- Interfaces with RDMA CQ/QP completion callbacks through embedded `ib_cqe`, `ib_sge`, and `ib_send_wr`.
- Interfaces with iSCSI target core through `iscsit_conn`, `iscsit_cmd`, and private-command storage.
- Interfaces with iSER wire protocol through embedded `struct iser_ctrl` and `struct iscsi_hdr`.

## Risks

- Receive payload alignment relies on pointer arithmetic in `isert_get_iser_hdr()` and `isert_get_data()`; buffer size or header size changes can break 512-byte alignment.
- The target header defines an `enum iser_conn_state` with the same tag name as the initiator header, so these private headers should not be included together in one translation unit.
- `struct isert_cmd` stores RDMA context state and target command pointers; completion and abort paths must coordinate ownership carefully.
- `struct isert_np` accepted/pending lists are shared between CM callbacks and accept threads, so mutex usage in implementation is required.

## Test/Build Signals

- Compile coverage comes from `ib_isert.c` using all structure fields and inline helpers.
- Structure layout must satisfy DMA mapping and CQE container assumptions.
- Runtime validation includes aligned login and normal receive buffers, correct CQE owner recovery, and state transitions through full-feature and teardown.
