# Research: sources/linux/drivers/infiniband/hw/erdma/erdma_eq.c

## Purpose
This file manages ERDMA event queues. It initializes/destroys AEQs and CEQs, arms event queue doorbells, handles asynchronous hardware events, dispatches completion events to CQs, and wires CEQs to MSI-X interrupts and tasklets.

## Important APIs/Data Structures
- `notify_eq()` writes the EQ doorbell record and MMIO doorbell with CI and arm bit.
- `get_next_valid_eqe()` checks EQ ownership at the current consumer index.
- `erdma_aeq_event_handler()` converts AEQ entries to RDMA CQ/QP events.
- `erdma_eq_common_init()` and `erdma_eq_destroy()` allocate/free coherent EQ buffers and DB records.
- `erdma_aeq_init()`, `erdma_ceqs_init()`, and `erdma_ceqs_uninit()` manage AEQ and CEQ lifecycle.
- `erdma_ceq_completion_handler()` dispatches CEQ entries to CQ completion handlers.

## Control Flow
AEQ initialization allocates an event queue, points its doorbell at the AEQ register, and writes queue address, depth, and doorbell-record DMA address to device registers. CEQ initialization repeats common EQ allocation for each completion vector, creates the hardware EQ through a command queue request, installs an IRQ, and schedules completion processing through a tasklet.

At runtime, the common IRQ path calls the AEQ handler directly for asynchronous events. The handler polls up to `MAX_POLL_CHUNK_SIZE` EQEs, emits `IB_EVENT_CQ_ERR` for CQ error events or `IB_EVENT_QP_FATAL` for other QP-related events, and rearms the AEQ. CEQ IRQs schedule a tasklet, which polls CEQ entries, finds each CQ by CQN, bumps kernel CQ command sequence when needed, invokes the CQ completion callback, and rearms the CEQ.

## Dependencies
- Depends on `erdma_verbs.h` for CQ/QP lookup and object conversions.
- Depends on command queue APIs for CEQ create/destroy commands.
- Uses PCI MSI-X vectors, IRQ affinity hints, tasklets, coherent DMA, DMA pools, and RDMA event callbacks.

## Integration Points
- `erdma_main.c` initializes AEQ before command queue/device init and CEQs after hardware init; it calls AEQ and command queue handlers from the common IRQ.
- CQ notification and completion dispatch integrate with `erdma_cq.c` polling.
- QP and CQ error events surface to RDMA consumers via object event handlers.

## Risks
- CEQ numbering is offset by one because EQ 0 is reserved for the command queue; off-by-one mistakes affect vector and doorbell selection.
- AEQ/CEQ handlers process only a bounded chunk per call; sustained event storms rely on interrupt rearming and subsequent interrupts.
- `erdma_ceq_uninit_one()` returns early if destroy command fails, potentially leaving DMA resources allocated.
- Tasklet-based completion handling must not race with CEQ teardown; `ready` gates new processing but pending tasklets still require careful lifecycle ordering.

## Test/Build Signals
- Probe validates AEQ and CEQ creation; failures abort device bring-up.
- Runtime signals include CQ completion callbacks on each CEQ vector, QP fatal and CQ error event delivery, and increasing EQ event/notify counters.
