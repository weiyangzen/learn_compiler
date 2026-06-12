# Research: sources/linux/drivers/infiniband/ulp/iser/iscsi_iser.h

## Purpose

`iscsi_iser.h` is the private interface for the iSER initiator driver. It centralizes protocol sizing constants, debug macros, connection/task state enums, RDMA descriptor structures, global driver state, and cross-file prototypes used by the iSCSI transport glue, initiator PDU path, memory registration path, and RDMA verbs path.

## Important APIs/Data Structures

- Constants define default/max sector and scatter-gather sizing, QP send/receive work request budgets, data-out inflight assumptions, and iSER header/login/RX buffer sizes.
- Enums: `iser_conn_state`, `iser_task_status`, `iser_data_dir`, and `iser_desc_type` describe connection lifecycle, task lifecycle, transfer direction, and TX descriptor role.
- Buffer/registration structures: `iser_data_buf`, `iser_mem_reg`, `iser_reg_resources`, `iser_fr_desc`, and `iser_fr_pool` model scatterlists, remote keys, fast registration resources, and descriptor pools.
- Wire/DMA descriptors: `iser_tx_desc`, `iser_rx_desc`, and `iser_login_desc` contain iSER/iSCSI headers, DMA addresses, SGEs, CQEs, and work requests.
- Connection state: `struct ib_conn` owns RDMA CM/QP/CQ/device/fastreg resources; `struct iser_conn` wraps it with libiscsi binding, state, completions, login/RX buffers, and negotiated limits.
- Per-task state: `struct iscsi_iser_task` ties one libiscsi task to TX descriptors, SCSI command, RDMA directions, registrations, data buffers, and protection buffers.

## Control Flow

The header does not execute control flow itself, but its declarations define the flow across the initiator implementation. `iscsi_iser.c` initializes and binds `iser_conn` and `iscsi_iser_task`; `iser_verbs.c` populates `ib_conn` and connection state transitions; `iser_initiator.c` fills TX/RX/login descriptors and handles completions; `iser_memory.c` updates data buffers and registration descriptors. Inline helpers convert CQE pointers back into their owning RX, TX, login, or connection objects.

## Dependencies

The header imports Linux networking, SCSI/libiscsi, SCSI device/command, DMA mapping, list/mutex/mempool/uio, socket address, InfiniBand verbs, RDMA CM, and `<scsi/iser.h>` protocol definitions. Its exported prototypes require the implementation files in the same `iser` directory to be compiled together.

## Integration Points

- Public-to-private bridge for the iSER initiator module: all listed iSER C files include this header.
- Protocol integration through `<scsi/iser.h>` structures such as `struct iser_ctrl` and iSER CM private data flags.
- RDMA integration through `ib_sge`, `ib_cqe`, `ib_send_wr`, `ib_reg_wr`, `ib_mr`, `rdma_cm_id`, QP, CQ, and PD members.
- SCSI/libiscsi integration through `iscsi_conn`, `iscsi_task`, `iscsi_session`, `scsi_cmnd`, and protection-operation accessors.

## Risks

- The QP sizing macros encode assumptions about inflight data-out counts and registration WRs; changes in send path behavior must keep these formulas aligned.
- `iser_rx_desc` is packed and has a hand-computed pad size, so field changes can silently affect alignment and receive buffer layout.
- The `iser_conn` state and completion fields are shared by asynchronous RDMA CM and libiscsi teardown paths, making lock discipline critical.
- Fast registration pool entries are reused across tasks; stale `need_inval`, `sig_protected`, or `desc` state can corrupt later RDMA operations.

## Test/Build Signals

- Any missing include or prototype mismatch will surface across all iSER initiator objects because this header is shared by `iscsi_iser.c`, `iser_initiator.c`, `iser_memory.c`, and `iser_verbs.c`.
- Build should validate structure layout references such as CQE container helpers and QP sizing constants.
- Runtime validation comes indirectly from successful login, command, Data-Out, PI, and teardown paths using these shared structures consistently.
