# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/lib/clock.h

## Purpose
Declares mlx5 clock, timer, and PPS state plus timestamp conversion helpers used by mlx5 datapaths and PTP lifecycle code.

## Important APIs/Data Structures
`struct mlx5_pps` stores pin capabilities, scheduled output timestamps, PPS enabled state, minimum NPPS timing, and armed input pins. `struct mlx5_timer` wraps a cyclecounter, timecounter, nominal multiplier, and overflow period. `struct mlx5_clock` holds the PTP clock pointer/info, seqlock, PPS info, timer, and shared flag. Public APIs include clock init/cleanup/load/unload, PTP index lookup, and conversion helpers for free-running and real-time timestamps.

## Control Flow
When PTP support is enabled, inline conversion reads `clock->lock` with sequence retry and converts hardware cycles through `timecounter_cyc2time()`. Real-time timestamps are converted directly from seconds/nanoseconds encoding. When PTP support is disabled, lifecycle helpers are stubs and conversions return zero.

## Dependencies
Includes Linux PTP clock kernel headers and relies on mlx5 capability macros from core headers. It references `struct mlx5_core_dev`, `struct mlx5_clock`, `ktime_t`, seqlock APIs, and timestamp format capability values.

## Integration Points
Used by CQE timestamp consumers through `mlx5_rq_ts_translator()` and `mlx5_sq_ts_translator()`, by ASO SQ creation to select timestamp format, and by the clock implementation in `clock.c`.

## Risks
The translator helpers choose real-time conversion solely from device timestamp format capabilities, so mismatched firmware configuration would produce wrong units. Stub conversions returning zero in non-PTP builds can mask timestamp dependencies. Consumers must not call conversion helpers with an uninitialized `mdev->clock`.

## Test/Build Signals
Compile with and without `CONFIG_PTP_1588_CLOCK`. Runtime checks should confirm RX/SQ translator selection for real-time, free-running, and mixed capabilities, and verify `mlx5_clock_get_ptp_index()` returns `-1` when no PHC is registered.
