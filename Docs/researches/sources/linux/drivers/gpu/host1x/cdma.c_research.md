# Research: sources/linux/drivers/gpu/host1x/cdma.c

## Purpose
Implements the software command-DMA manager for host1x channels, including push-buffer allocation, submission begin/end handling, sync-queue cleanup, and timeout recovery coordination.

## Important APIs/data structures
`host1x_cdma_init()`, `host1x_cdma_deinit()`, `host1x_cdma_begin()`, `host1x_cdma_push()`, `host1x_cdma_push_wide()`, `host1x_cdma_end()`, `host1x_cdma_update()`, and `host1x_cdma_update_sync_queue()` operate on `struct host1x_cdma` and its embedded `struct push_buffer` and sync queue.

## Control flow
Initialization allocates a circular write-combined push buffer, optionally maps it through the host IOMMU, and installs the hardware restart opcode through the pushbuffer op. Submissions lock CDMA, check syncpoint lockout, start hardware if needed, emit two-word or four-word command slots, flush DMAPUT, then queue the job until its syncpoint threshold expires. The workqueue walks the sync queue, unpins completed jobs, frees push-buffer slots, and wakes waiters. Timeout recovery freezes hardware, optionally CPU-increments recoverable syncpoints or cancels future jobs on the same syncpoint, then resumes from a computed GET pointer.

## Dependencies
Depends on DMA/IOMMU allocation APIs, completions, workqueues, `host1x_job_unpin()`, syncpoint expiration helpers, hardware CDMA ops in `dev.h`, and trace/debug hooks.

## Integration points
Called by channel hardware submission code after job pinning. Completion is driven by submit-complete fences and syncpoint interrupts, while runtime suspend uses channel stop paths that wait for the CDMA sync queue to drain.

## Risks
Push-buffer wrap handling, wide-gather padding, IOMMU unmap/free ordering, and event-completion state are concurrency-sensitive. Timeout recovery can lock syncpoints or rewrite queued slots, so incorrect thresholds or slot counts can leak pins or replay unsafe commands.

## Test/build signals
Build coverage comes from host1x driver compilation with both old and new `HOST1X_HW` variants. Runtime signals are ftrace CDMA events, debugfs status dumps, timeout warnings, and successful syncpoint/fence completion under job submission stress.
