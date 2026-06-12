# Research: sources/linux/include/trace/events/rdma_core.h

## Purpose
Defines the `rdma_core` trace system for completion queue scheduling/processing/allocation and memory-region allocation/deregistration.

## Important APIs/Data Structures
`cq_schedule`, `cq_reschedule`, `cq_process`, `cq_poll`, `cq_drain_complete`, `cq_modify`, `cq_alloc`, `cq_alloc_error`, `cq_free`, `mr_alloc`, `mr_integ_alloc`, and `mr_dereg`. Important structures include RDMA `ib_cq`, `ib_device`, completion vectors, poll contexts, and memory region descriptors.

## Control Flow
RDMA core call sites emit events around CQ lifecycle, polling, rescheduling, draining, and MR lifecycle. Assignments snapshot device names, CQ pointers, queue sizes, completion counts, vector/context fields, access flags, iova/length, and error codes.

## Dependencies
Includes `linux/tracepoint.h` and `rdma/ib_verbs.h`.

## Integration Points
RDMA tracing tools use these events to correlate CQ behavior and MR registration costs/errors across RDMA devices and clients.

## Risks
Pointer values, DMA-like addresses, and device names expose RDMA resource layout. CQ poll traces can be high volume. MR access/length fields require careful interpretation with caller context.

## Test/Build Signals
Build validates IB verbs type access. Runtime signals are CQ allocation/poll/free and MR allocation/deregistration events during RDMA application or kernel-client activity.
