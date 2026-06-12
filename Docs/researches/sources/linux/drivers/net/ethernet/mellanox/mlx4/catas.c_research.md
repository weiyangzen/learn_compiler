# Research: sources/linux/drivers/net/ethernet/mellanox/mlx4/catas.c

## Purpose
This file implements mlx4 catastrophic/internal error detection and recovery orchestration. It polls firmware health state, enters the persistent internal-error state, resets PF or VF paths, and notifies clients.

## Important APIs/Data Structures
Important APIs are `mlx4_comm_internal_err()`, `mlx4_enter_error_state()`, `mlx4_start_catas_poll()`, `mlx4_stop_catas_poll()`, `mlx4_catas_init()`, and `mlx4_catas_end()`. The module parameter `internal_err_reset` controls whether reset is attempted. The file uses `struct mlx4_dev_persistent`, `struct mlx4_priv`, timer state in `priv->catas_err`, and workqueue state in `persist->catas_work`/`catas_wq`.

## Control Flow
`mlx4_start_catas_poll()` maps the PF catastrophic error buffer when not a slave and starts a timer. `poll_catas()` checks VF communication-channel internal-error bits or PF mapped error buffer contents, also honoring the persistent internal-error state. On detection it queues `catas_reset()`, which calls `mlx4_handle_error_state()`. That function enters error state, locks devlink, and restarts the device if the interface is up and not being deleted.

## Dependencies
The file depends on PCI config access, timers, workqueues, module parameters, MMIO mapping, devlink locking via helpers, and reset/restart/dispatch functions declared through `mlx4.h`.

## Integration Points
`cmd.c` calls `mlx4_report_internal_err_comm_event()` and `mlx4_cmd_wake_completions()` during error handling, while this file calls those command-layer hooks from reset paths. `crdump.c` is integrated through `mlx4_crdump_collect()` before master reset.

## Risks
The recovery path can call `BUG_ON(1)` if reset fails while PCI remains online. VF reset depends on communication-channel toggle synchronization and advertised reset capability. Timer/workqueue teardown must avoid queued recovery during device deletion. The module parameter can disable recovery entirely.

## Test/Build Signals
Build requires reset, restart, devlink, and command wakeup symbols. Runtime signals include periodic polling, mapped error buffer dumps, internal-error event dispatch, command completion wakeups, successful PF/VF reset, and no workqueue activity after `mlx4_catas_end()`.
