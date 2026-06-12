# Research: sources/linux/drivers/ufs/core/ufs-mcq.c

## Purpose
`ufs-mcq.c` implements UFS Multi-Circular Queue support: queue count configuration, DMA allocation, MCQ register programming, completion processing, queue enable/disable, ESI setup, SQ cleanup, and MCQ abort handling.

## Important APIs/Data Structures
- Public APIs include `ufshcd_mcq_config_mac()`, `ufshcd_mcq_req_to_hwq()`, `ufshcd_mcq_queue_cfg_addr()`, `ufshcd_get_hba_mac()`, `ufshcd_mcq_memory_alloc()`, `ufshcd_mcq_read_cqis()`, `ufshcd_mcq_write_cqis()`, `ufshcd_mcq_read_mcqiacr()`, `ufshcd_mcq_write_mcqiacr()`, `ufshcd_mcq_compl_all_cqes_lock()`, `ufshcd_mcq_poll_cqe_lock()`, `ufshcd_mcq_make_queues_operational()`, `ufshcd_mcq_enable()`, `ufshcd_mcq_disable()`, `ufshcd_mcq_enable_esi()`, `ufshcd_mcq_config_esi()`, `ufshcd_mcq_init()`, `ufshcd_mcq_sq_cleanup()`, and `ufshcd_mcq_abort()`.
- Module parameters `rw_queues`, `read_queues`, and `poll_queues` bound queue counts to CPU counts and controller limits.
- Core data structures are `struct ufs_hba`, `struct ufs_hw_queue`, `struct cq_entry`, `struct utp_transfer_req_desc`, blk-mq request/hctx state, and SCSI command private `struct ufshcd_lrb`.

## Control Flow
- Initialization calculates queue distribution, asks variant ops to configure MCQ resources/runtime mappings, allocates `hba->uhq`, and initializes per-queue locks and sizes.
- Memory allocation creates coherent SQE and CQE rings per hardware queue.
- Operational setup writes queue base addresses, doorbell/status offsets, cached MMIO pointers, interrupt enables, and SQ/CQ attributes before enabling queues.
- Completion processing reads CQ tail, loops until head catches tail, derives task tags from CQE or command descriptor address, completes one CQE, clears it, and advances CQ head.
- SQ cleanup and abort stop a submission queue, locate or clean the target command, restart the queue, and fall back to device task abort if the command has already left the SQ.

## Dependencies
Depends on DMA coherent allocation, blk-mq, SCSI command/request state, UFSHCI MCQ registers, variant operations from `ufshcd-priv.h`, Linux I/O polling helpers, and UFS error/abort helpers.

## Integration Points
MCQ is the high-performance queueing backend used by the UFS core when supported. It integrates with the block layer hardware queues, UFS interrupts, error handler, task abort path, and vendor-specific resource mapping callbacks.

## Risks
Queue count math must respect controller capabilities and leave at least one non-poll queue. Completion tag derivation differs for UFSHCI before and after 4.1, and wrong mapping can complete the wrong request. SQ stop/start polling and broken-RTC quirks affect abort reliability. Locking around CQ and SQ state is critical.

## Test/Build Signals
`ufs-mcq.o` is always part of `ufshcd-core`. Signals include builds with MCQ-capable configs, queue parameter validation, I/O under interrupt and poll queues, reset/error-handler completion draining, and abort tests that exercise SQ search, cleanup, and device task abort.
