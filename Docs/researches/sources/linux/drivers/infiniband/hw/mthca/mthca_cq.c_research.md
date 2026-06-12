# Research: sources/linux/drivers/infiniband/hw/mthca/mthca_cq.c

## Purpose
This file manages mthca completion queues: CQ buffer allocation, hardware context initialization, polling CQEs into verbs work completions, arming notifications, cleaning QP completions, resize copying, async CQ events, and teardown.

## Important APIs/Data Structures
- `struct mthca_cq_context` is the firmware CQ context mailbox image.
- `struct mthca_cqe` and `struct mthca_err_cqe` describe normal and error CQ entries.
- `mthca_poll_cq()` is the verbs polling entry point.
- `mthca_tavor_arm_cq()` and `mthca_arbel_arm_cq()` arm CQ notifications through hardware-specific doorbell formats.
- `mthca_init_cq()` / `mthca_free_cq()` create and destroy firmware CQs.
- `mthca_cq_completion()`, `mthca_cq_event()`, and `mthca_cq_clean()` handle events and cleanup around QP transitions.

## Control Flow
CQ creation allocates a CQN, maps memfree table entries and doorbell records when needed, allocates a mailbox and optional kernel CQ buffer, fills a CQ context, issues `SW2HW_CQ`, and inserts the CQ into the lookup array. Polling locks the CQ, repeatedly consumes software-owned CQEs, maps each to a QP and WR ID, fills `ib_wc`, handles error syndromes, returns CQEs to hardware, updates the consumer index, and handles a pending resize buffer swap when the old CQ drains.

## Dependencies
- Uses RDMA pack/opcode definitions, mthca command wrappers, memfree table/db helpers, allocator/buffer helpers, and doorbell helpers.
- Depends on QP/SRQ code for WR ID arrays, SRQ WQE freeing, QP lookup, and freeing error WQEs.
- Uses Linux spin locks, wait queues, memory barriers, and coherent DMA buffer registration.

## Integration Points
- EQ completion events call `mthca_cq_completion()`.
- Provider CQ operations call polling and arm helpers.
- QP reset paths call `mthca_cq_clean()` to remove stale completions.
- HCA setup initializes the CQ table before QP and AV tables.

## Risks
- CQ owner-bit handling and barriers are correctness-critical; reading a CQE before ownership is stable can produce bogus completions.
- Tavor and Arbel consumer-index update mechanisms differ.
- Error CQEs may represent multiple flushed WQEs on Tavor, so `handle_error_cqe()` can retain a modified CQE instead of freeing it.
- CQ resize requires careful consumer-index masking and buffer swapping.

## Test/Build Signals
- Build signal is successful linkage with QP/SRQ/MR and command code.
- Runtime signals include correct send/receive completions, CQ notification delivery, CQ resize behavior, and async CQ error reporting without refcount waits hanging on free.
