# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_timer.c

## Purpose
Implements the internal periodic synchronization timer used on newer devices to drive firmware-side heartbeat, RL, and telemetry events at a fixed 200 ms cadence.

## Important APIs/Data Structures
Exports `adf_timer_start` and `adf_timer_stop`.

## Control Flow
Start allocates `struct adf_timer`, captures the initial wall-clock time, initializes delayed work, and queues the first 200 ms tick. Each work execution immediately re-queues itself, computes elapsed periods relative to the initial timestamp, and sends `adf_send_admin_tim_sync` to firmware. Stop cancels the delayed work and frees the timer context.

## Dependencies
Uses delayed work on the misc workqueue, ktime helpers, and admin timer-sync messaging.

## Integration Points
Called from `adf_init.c` through hardware callbacks on devices that need host-driven periodic sync; heartbeat debugfs logic also checks for the presence of `accel_dev->timer` when clamping heartbeat intervals.

## Risks
Because the timer self-requeues before sending the admin sync, a persistent sync failure does not stop future attempts. That is good for resilience but means noisy repeated errors if firmware stops responding.

## Test/Build Signals
Stable periodic admin syncs and the expected minimum heartbeat interval on timer-driven devices are the main runtime signals.
