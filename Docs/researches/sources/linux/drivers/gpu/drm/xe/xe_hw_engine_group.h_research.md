# Research: sources/linux/drivers/gpu/drm/xe/xe_hw_engine_group.h

## Purpose
`xe_hw_engine_group.h` declares the API for hardware engine group setup and execution-mode coordination.

## Important APIs/Data Structures
- `xe_hw_engine_setup_groups` assigns initialized hardware engines to resource-sharing groups.
- Add/delete APIs manage exec queue membership in a group.
- `xe_hw_engine_group_get_mode` and `xe_hw_engine_group_put` provide scoped access to a requested execution mode.
- `xe_hw_engine_group_find_exec_mode` maps an exec queue's VM mode to LR or DMA-fence execution.
- `xe_hw_engine_group_resume_faulting_lr_jobs` schedules asynchronous resume work.

## Control Flow
- Engine init creates groups, queue lifecycle attaches/detaches queues, execution paths acquire a mode, and completion paths release it.
- Mode acquisition may suspend LR queues or wait DMA-fence jobs, depending on the transition.

## Dependencies
- Includes `xe_hw_engine_group_types.h`.
- Forward-declares DRM device, exec queue, GT, and sync entry types.

## Integration Points
- Included by hardware engine init, exec queue lifecycle, scheduler/exec paths, and VM mode coordination code.
- The get/put API defines locking boundaries around shared hardware-resource execution.

## Risks
- The get/put pairing is mandatory because `get_mode` returns with the group's read semaphore held.
- Passing sync arrays only matters for transitions from LR to DMA-fence mode when dependencies exist.

## Test/Build Signals
- Build validation is prototype consistency with `xe_hw_engine_group.c`.
- Runtime validation includes correct group setup and balanced mode acquisition/release under LR and DMA-fence workloads.
