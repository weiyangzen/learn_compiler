# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/monitor_stats.h

## Purpose
Declares the mlx5e monitor-counter support interface for event-driven stats refresh.

## Important APIs/Data Structures
Exports `mlx5e_monitor_counter_supported()`, `mlx5e_monitor_counter_init()`, and `mlx5e_monitor_counter_cleanup()`. It relies on `struct mlx5e_priv` from `en.h` users without including it directly in this small header.

## Control Flow
Callers test support, initialize monitor counters during device setup, and clean them up during teardown. Implementation registers firmware EQ notifiers and arms counters.

## Dependencies
The declarations depend on mlx5e private state containing monitor-counter work and notifier members. The implementation depends on firmware command definitions and EQ notifier support.

## Integration Points
Used by mlx5e stats and device lifecycle code outside this subset to add event-driven counter refresh when firmware supports it.

## Risks
The implementation notes that init/cleanup assume support has already been checked. Skipping that check can lead to ineffective or unsupported firmware commands.

## Test/Build Signals
Compilation validates that callers see the prototypes. Runtime checks should verify supported and unsupported devices both initialize cleanly through the surrounding lifecycle.
