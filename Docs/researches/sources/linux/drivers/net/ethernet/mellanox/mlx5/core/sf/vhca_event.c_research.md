# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/sf/vhca_event.c

## Purpose
This file implements VHCA state-change event infrastructure for mlx5 SF support. It arms firmware events, receives EQ notifications, queries current VHCA state, fans events out through per-index workqueues, and notifies SF subsystems through a blocking notifier chain.

## Important APIs/Data Structures
Public APIs are `mlx5_cmd_query_vhca_state()`, `mlx5_modify_vhca_sw_id()`, `mlx5_vhca_event_arm()`, `mlx5_vhca_events_work_enqueue()`, `mlx5_vhca_state_cap_handle()`, `mlx5_vhca_state_notifier_init()`, `mlx5_vhca_event_init()`, `mlx5_vhca_event_cleanup()`, `mlx5_vhca_event_work_queues_flush()`, `mlx5_vhca_event_start()`, `mlx5_vhca_event_stop()`, `mlx5_vhca_event_notifier_register()`, and unregister. `struct mlx5_vhca_event_work` carries a function ID event through workqueue execution. `struct mlx5_vhca_events` stores one workqueue handler per `MLX5_DEV_MAX_WQS`.

## Control Flow
Initialization creates the blocking notifier head and per-index workqueues when VHCA events are supported. Start registers an EQ notifier for `VHCA_STATE_CHANGE`. The EQ notifier allocates work, captures the function ID, and queues it based on `function_id % MLX5_DEV_MAX_WQS`. The worker queries state and software function ID, rearms firmware event delivery, traces the event, and calls the blocking notifier chain. Stop unregisters EQ notifications and flushes workqueues.

## Dependencies
The file depends on mlx5 command execution, VHCA firmware layouts, EQ notifier registration, workqueues, blocking notifier chains, capability macros, and VHCA tracepoints.

## Integration Points
`sf/devlink.c` updates devlink SF state from the notifier. `sf/dev/dev.c` creates/removes auxiliary devices from notifier events. `sf/hw_table.c` completes deferred hardware ID frees from allocated-state events.

## Risks
If events are not rearmed after query, subsequent state changes can be lost. Workqueue allocation failures drop events. Event ordering is preserved only within the same modulo workqueue, so consumers must tolerate cross-function concurrency. Stop must flush all queues to avoid use-after-free of device state.

## Test/Build Signals
Runtime tests should verify capability programming, EQ event receipt, state query, event rearm, notifier delivery to all SF consumers, trace output, and flush behavior during teardown.
