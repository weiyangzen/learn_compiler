# Research: sources/linux/drivers/infiniband/hw/efa/efa_com.h

## Purpose
`efa_com.h` declares the EFA communication-layer structures and APIs shared by low-level admin/MMIO/event queue code and higher-level EFA driver code.

## Important APIs/Data Structures
- `struct efa_com_admin_sq` and `struct efa_com_admin_cq` model coherent admin submission/completion rings, DMA addresses, locks, counters, doorbells, and phase bits.
- `struct efa_com_admin_queue` combines AQ/ACQ rings, completion contexts, queue state bits, semaphore-based command slots, stats, and context-pool state.
- `struct efa_com_aenq` models the asynchronous event notification queue with entries, handlers, DMA address, counters, vector, depth, and phase.
- `struct efa_com_mmio_read` stores the read-less MMIO DMA response buffer, sequence number, timeout, and serialization lock.
- `struct efa_com_dev` is the low-level device object containing admin, AENQ, register BAR, DMA/logging backpointers, supported features, DMA width, and MMIO-read state.
- `struct efa_com_eq` and create/destroy parameter/result structs model completion event queues.
- API declarations include admin init/destroy, EQ init/destroy, device reset, polling mode switch, MMIO read setup/teardown, version/DMA queries, command execution, and interrupt handlers.

## Control Flow
The header is declarative. Its state fields are manipulated by `efa_com.c`: init functions allocate rings and set phase/counter fields, command execution consumes `avail_cmds` and completion contexts, and interrupt handlers scan rings based on phase bits and invoke configured callbacks.

## Dependencies
It includes Linux delay/device/DMA/semaphore/sched headers, RDMA verbs, and EFA common/admin/register definition headers. Consumers must provide valid `dmadev`, `efa_dev`, and `reg_bar` pointers before calling init APIs.

## Integration Points
`struct efa_dev` in `efa.h` embeds `struct efa_com_dev`. Verbs and command wrapper code use the exported APIs to submit firmware commands and manage event queues. MSI-X setup code binds interrupts to `efa_com_admin_q_comp_intr_handler()`, `efa_com_aenq_intr_handler()`, and `efa_com_eq_comp_intr_handler()`.

## Risks
The communication state is shared between process context and interrupt context, so locks and state bits must be respected by all users. `EFA_MAX_HANDLERS` bounds AENQ group dispatch; unsupported groups rely on an unimplemented handler. `completion_timeout` is in microseconds while `poll_interval` is in milliseconds, so callers must not mix units. Queue depths must be powers of two for mask-based ring indexing in `efa_com.c`.

## Test/Build Signals
Build coverage requires all included generated register/admin definitions. Runtime signals include admin init/destroy, command submission, AENQ dispatch, EQ interrupt delivery, reset, and MMIO read setup. Static or runtime assertions around ring depths would help protect the mask-based index assumptions.
