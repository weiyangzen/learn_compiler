# Research: sources/linux/drivers/gpu/drm/xe/xe_hw_engine_group_types.h

## Purpose
`xe_hw_engine_group_types.h` defines the execution-mode enum and group state used to coordinate resource-sharing hardware engines.

## Important APIs/Data Structures
- `enum xe_hw_engine_group_execution_mode` has `EXEC_MODE_LR` for long-running faulting execution and `EXEC_MODE_DMA_FENCE` for DMA-fence-mode execution.
- `struct xe_hw_engine_group` stores the exec queue list, resume work item, resume workqueue, mode semaphore, and current mode.

## Control Flow
- Groups are allocated during hardware engine initialization.
- Exec queues are linked into `exec_queue_list`.
- Mode transitions are serialized by `mode_sem`; resume work runs asynchronously on `resume_wq`.
- `cur_mode` determines whether switching requires LR suspension or DMA-fence waiting.

## Dependencies
- Includes force-wake, LRC, and register save/restore type headers, though this file's own structure primarily uses list/workqueue/rwsem types through included kernel context.

## Integration Points
- Embedded by pointer in `struct xe_hw_engine` and used by exec queues through group membership links.
- Consumed by `xe_hw_engine_group.c` and API users that request execution modes.

## Risks
- The list and semaphore define concurrency ownership; direct manipulation outside group APIs risks list corruption or mode races.
- `cur_mode` default is zero, so allocated zeroed groups start in `EXEC_MODE_LR`.

## Test/Build Signals
- Build validation ensures all users see the enum and group fields.
- Runtime validation is stable queue list membership and correct mode state transitions.
