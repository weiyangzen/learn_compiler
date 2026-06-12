# Research: sources/linux/drivers/net/ethernet/qlogic/qed/qed_roce.c

## Purpose
`qed_roce.c` implements RoCE-specific RDMA behavior for QED. It handles RoCE async events, QP CID allocation, responder/requester create/modify/query/destroy ramrods, RoCE parser setup, DPM/DCBX interactions, and QP resource release after firmware completion.

## Important APIs/Data Structures
- `qed_roce_setup()`, `qed_roce_init_hw()`, and `qed_roce_stop()` initialize async callbacks, parser registers, and shutdown waiting.
- `qed_roce_alloc_cid()` allocates adjacent responder/requester CIDs and dynamic ILT context.
- `qed_roce_modify_qp()`, `qed_roce_query_qp()`, and `qed_roce_destroy_qp()` implement the RoCE QP state machine operations called by common RDMA code.
- Internal helpers create, modify, query, and destroy responder and requester halves separately.
- `qed_roce_async_event()` dispatches firmware async events and frees real CIDs on `ROCE_ASYNC_EVENT_DESTROY_QP_DONE`.

## Control Flow
QP creation starts in common RDMA code with CID allocation. Transition from RESET/INIT to RTR creates the responder. RTR to RTS creates the requester and modifies the responder. RTS/SQD steady-state transitions post modify ramrods to one or both halves. Transition to ERR moves offloaded halves to error. Transition to RESET destroys responder and requester halves and preserves CQ producer output. Actual CID bitmap release for offloaded QPs waits for async destroy events through `qed_roce_free_real_icid()`, which frees the paired CID allocation only after both real CIDs are clear.

## Dependencies
The file depends on common RDMA structures and helpers, QED SPQ ramrods, context manager CID starts, DCBX priority-to-TC mapping, LL2/MCP/hardware register APIs, VLAN priority definitions, and RoCE firmware HSI structures. It uses register constants from `qed_reg_addr.h`.

## Integration Points
`qed_rdma.c` delegates RoCE setup, hardware initialization, QP CID allocation, query, modify, destroy, and DPM/DCBX behavior here. The async callback is registered for `PROTOCOLID_ROCE`. RoCE parser setup uses `PRS_REG_SEARCH_ROCE` and `PRS_REG_LIGHT_L2_ETHERTYPE_EN`; DPM behavior is coordinated with common `qed_rdma_dpm_conf()`.

## Risks
RoCE QPs use adjacent CID pairs; allocation failure or non-adjacent allocation must release both IDs correctly. Destroy completion is partly asynchronous, so shutdown waits up to about two seconds unless recovery is in progress. IRQ/ORQ DMA buffers are freed only after successful destroy ramrods to avoid firmware use-after-free. State transitions outside the handled matrix may do little beyond updating cached QP state.

## Test/Build Signals
Build with RDMA/RoCE enabled and firmware HSI definitions present. Runtime validation should cover QP transitions RESET/INIT->RTR->RTS->SQD->RTS->ERR/RESET, query before and after offload, XRC initiator/target paths, VLAN priority traffic-class selection, async destroy CID release, parser enablement, and DPM behavior after DCBX changes.
