# Research: sources/linux/drivers/gpu/drm/xe/xe_hw_engine_group.c

## Purpose
`xe_hw_engine_group.c` coordinates groups of hardware engines that share resources such that long-running faulting queues and DMA-fence-mode jobs must not progress concurrently. It creates groups, attaches exec queues, switches execution modes, suspends/resumes faulting LR queues, and waits for DMA-fence jobs when returning to LR mode.

## Important APIs/Data Structures
- Public APIs are `xe_hw_engine_setup_groups`, add/delete exec queue, `xe_hw_engine_group_get_mode`, `xe_hw_engine_group_put`, `xe_hw_engine_group_find_exec_mode`, and `xe_hw_engine_group_resume_faulting_lr_jobs`.
- Groups contain an exec queue list, mode semaphore, current mode, and a per-group workqueue for asynchronous LR resume.
- Engine grouping is by class: render+compute, copy, and video decode+enhance.
- Mode values are `EXEC_MODE_LR` and `EXEC_MODE_DMA_FENCE`.

## Control Flow
- Group setup allocates three managed groups and assigns each initialized engine to the appropriate group based on class.
- Adding a queue skips preempt-fence VMs, acquires the group write lock, suspends the new faulting queue if the group is currently in DMA-fence mode, schedules LR resume work if needed, then links the queue.
- Deleting a queue removes it under the write lock.
- `get_mode` first takes a read lock if the requested mode already matches. Otherwise it upgrades through a write lock, switches mode, and downgrades back to a read lock for the caller.
- Switching from LR to DMA-fence suspends faulting LR jobs unless dependencies require waiting first; switching from DMA-fence to LR waits for non-LR queues' last fences.
- `put` releases the read side acquired by `get_mode`.
- Resume work reacquires LR mode and resumes faulting queues if the group was not already in LR mode.

## Dependencies
- Uses DRM managed allocation, workqueues, rwsems, DMA fences, exec queue ops, VM mode helpers, sync wait helpers, and GT stats.
- Requires hardware engine metadata from GT initialization and queue links in `struct xe_exec_queue`.

## Integration Points
- Called from hardware engine initialization to assign `hwe->hw_engine_group`.
- Exec queue creation/destruction adds or removes queues from the group.
- Exec IOCTL or scheduler paths call `get_mode` before running LR or DMA-fence work and must call `put` after protected execution.
- Queue ops `suspend`, `suspend_wait`, and `resume` are used to coordinate mode transitions.

## Risks
- `get_mode` has lock ownership semantics; callers must always pair success with `xe_hw_engine_group_put`.
- Dependency handling can return `-EAGAIN`, wait syncs, and retry; incorrect caller assumptions could deadlock or break ordering.
- Queue list membership is protected by the group semaphore, and queue links must not be reused without deletion.
- DMA fence wait is deliberately non-interruptible and not meant for direct user IOCTL call paths.
- Asynchronous resume work depends on group lifetime managed by DRM actions.

## Test/Build Signals
- Build coverage requires VM fault/preempt modes, exec queue ops, sync entries, and GT stats.
- Runtime signals include successful mode switches under mixed LR and DMA-fence workloads, suspend/resume counts in GT stats, and no list corruption when queues are added/removed during mode transitions.
