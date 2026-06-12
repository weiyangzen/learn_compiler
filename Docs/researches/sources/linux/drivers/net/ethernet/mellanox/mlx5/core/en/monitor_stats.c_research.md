# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/monitor_stats.c

## Purpose
Configures firmware monitor counters that generate events on selected PPCNT and queue-counter conditions, then refreshes mlx5e stats when such events arrive.

## Important APIs/Data Structures
The file declares required PPCNT and Q-counter counts for set 1. Public functions are `mlx5e_monitor_counter_supported()`, `mlx5e_monitor_counter_init()`, and `mlx5e_monitor_counter_cleanup()`. The private event handler uses `priv->monitor_counters_nb` and work item `priv->monitor_counters_work`.

## Control Flow
Support probing iterates all scalable-device functions and checks monitor-counter capabilities. Init initializes work and notifier, registers an EQ notifier on every device, programs monitor-counter entries, arms each device, and queues a stats update. On monitor-counter events, the notifier queues work; work updates NDO stats under `state_lock` and rearms monitor counters. Cleanup clears programmed counters, unregisters notifiers, and cancels work.

## Dependencies
Depends on `en.h`, `monitor_stats.h`, `lib/eq.h`, mlx5 command opcodes, scalable-device iteration, and firmware fields for PPCNT/Q counters.

## Integration Points
Integrated with mlx5 EQ notifier infrastructure and mlx5e stats update paths. It watches Ethernet error/discard counters and RX out-of-buffer queue counters.

## Risks
Init comments require callers to check support first; calling unconditionally may program unsupported counters. Work runs asynchronously after events, so cleanup must unregister and cancel in the right order. The command helpers ignore command return values in several setup/arm paths, limiting error visibility.

## Test/Build Signals
Runtime signals include monitor-counter EQ events, `mlx5e_stats_update_ndo_stats()` execution, and rearming commands. Cleanup should leave firmware with zero counters programmed and no pending monitor work.
