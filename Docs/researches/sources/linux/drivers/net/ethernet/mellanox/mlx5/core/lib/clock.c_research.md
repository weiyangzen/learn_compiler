# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/lib/clock.c

## Purpose
Implements mlx5 hardware clock and PTP support. It registers PHC devices, converts free-running or real-time hardware timestamps, supports set/adjust/frequency operations, handles PPS input/output, exposes cross timestamps when supported, and coordinates a shared clock across related VHCA functions.

## Important APIs/Data Structures
Public lifecycle APIs are `mlx5_init_clock()`, `mlx5_cleanup_clock()`, `mlx5_clock_load()`, and `mlx5_clock_unload()`. Internal `struct mlx5_clock_priv` wraps `struct mlx5_clock`, current owner device, shared-clock mutex, and event owner. `struct mlx5_clock_dev_state` stores per-device devcom component, PPS notifier, and output work. The PTP callbacks implement get/set time, adjtime, adjfine, adjphase, PPS enable, pin verify, crosststamp, and overflow maintenance.

## Control Flow
Initialization checks device frequency, allocates clock state, optionally discovers a real-time clock identity and joins/creates a shared devcom clock, then initializes PTP state. Timer setup configures cyclecounter/timecounter, IB clock info page, overflow period, cross timestamp support, and real-time synchronization. Load registers the PPS EQ notifier and arms PPS input on the active event device. PTP callbacks lock the shared clock if needed, access registers or internal timer mappings, update the timecounter under seqlock, and refresh the shared clock info page. Cleanup unregisters PTP, frees clock info/pin config, and unregisters shared devcom membership.

## Dependencies
Depends on Linux PTP clock framework, timecounter/cyclecounter APIs, system cross timestamp APIs on x86 or ARM arch timer, mlx5 registers (`MRTCQ`, `MTUTC`, `MTPPS`, `MTPPSE`, `MTCTR`, `MTPTM`), EQ notifier APIs, devcom shared-clock components, and mlx5 capability macros.

## Integration Points
Network and RDMA datapaths use `mdev->clock` and `clock_info` to translate CQE timestamps. `aso.c` queries SQ timestamp format through `clock.h`. Shared-clock registration uses devcom so multiple functions with the same real-time clock identity share one PHC. PPS events arrive through EQ notifier registration in `mlx5_clock_load()`.

## Risks
Shared-clock ownership is delicate: `clock_priv(clock)->mdev` can move to a peer during unregister, and PPS event arming must move with it. Register support varies by firmware, so many paths need capability gates. Timecounter updates require seqlock discipline to avoid inconsistent timestamp conversion. PTP output supports different behavior in real-time versus internal-timer mode. There is a comment noting `clock->ptp` can be NULL if registration fails before PPS event delivery.

## Test/Build Signals
Requires `CONFIG_PTP_1588_CLOCK` for real functionality. Runtime signals include PHC registration, `ptp_clock_index()`, valid `clock_info`, periodic overflow worker execution, successful PPS pin configuration, and crosststamp availability only when PTM source time is valid. Tests should cover real-time and free-running timestamp modes, shared-clock multi-function init/unregister, PPS in/out, time/frequency adjustment, and device unload while PPS work is pending.
