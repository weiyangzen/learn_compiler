# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/fw_reset.c

## Purpose
`fw_reset.c` implements firmware reset orchestration for mlx5 devices, including devlink control of remote reset acceptance, MFRL register operations, live patch events, PCI sync reset negotiation, reset polling, PCI link/bus reset execution, and reset-event workqueue handling.

## Important APIs/Data Structures
`struct mlx5_fw_reset` stores the core device, event notifier, single-thread reset workqueue, work items for live patch/request/unload/reload/now/abort/timeout, reset flags, reset method, timer, completion, and return status.

Public APIs include `mlx5_fw_reset_query()`, `mlx5_fw_reset_set_reset_sync()`, `mlx5_fw_reset_set_live_patch()`, `mlx5_fw_reset_in_progress()`, `mlx5_fw_reset_verify_fw_complete()`, `mlx5_fw_reset_wait_reset_done()`, `mlx5_sync_reset_unload_flow()`, `mlx5_fw_reset_events_start()`, `mlx5_fw_reset_events_stop()`, `mlx5_drain_fw_reset()`, `mlx5_fw_reset_init()`, and `mlx5_fw_reset_cleanup()`.

## Control Flow
Initialization checks MFRL support, allocates reset state, creates `mlx5_fw_reset_events`, registers the devlink `enable_remote_dev_reset` parameter, initializes work items, and initializes a completion. Event start registers a general-event EQ notifier.

On PCI sync reset request events, the worker reads the reset method, checks whether reset-now is safe, honors the NACK flag, tries to acquire devlink locking for external resets, marks reset requested, stops health polling, starts reset polling, sets `RESET_IN_PROGRESS`, and sends ACK or NACK through MFRL. Later reset events queue unload, now, reload, or abort work. Reset-now performs fast teardown and then PCI link toggle or hot reset. Unload flow unloads the driver, acknowledges firmware reset state, waits for reset action/drop mode, and may perform PCI reset.

`mlx5_fw_reset_wait_reset_done()` waits for completion, handles delayed reload if required, and clears pending-completion state. Drain blocks new work, cancels queued work, and clears outstanding reset request state.

## Dependencies
The file depends on devlink, mlx5 EQ notifications, MFRL register access, firmware tracer reload, health polling/recovery helpers, PCI and PCIe capability APIs, SF table state, and mlx5 timeout values.

## Integration Points
Devlink firmware reload/activate paths call sync reset APIs. Health polling is temporarily stopped during sync reset and restarted on abort/timeout. Driver load/unload helpers are invoked during remote and local reset completion. EQ general events are the asynchronous trigger source.

## Risks
The reset path has many flags with cross-workqueue semantics. Missing a flag clear can leave reset stuck or block future resets. PCI reset methods require bridge access, no conflicting hotplug interrupt configuration, matching device IDs under the bridge, and SF removal constraints. Workqueue drain must occur before cleanup to avoid use-after-free.

## Test/Build Signals
Runtime signals include devlink extack messages for sync reset state, warnings for ACK/NACK failures, reset timeouts, fast teardown failures, PCI link toggle/hot reset errors, and "reset reload flow aborted" if PCI reads do not recover.
