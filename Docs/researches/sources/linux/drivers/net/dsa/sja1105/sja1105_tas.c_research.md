# Research: sources/linux/drivers/net/dsa/sja1105/sja1105_tas.c

## Purpose

This file implements SJA1105 Time-Aware Shaper support. It translates `tc-taprio` and global `tc-gate` virtual-link gate schedules into SJA1105 static scheduling tables, validates timing conflicts and hardware limits, reloads schedule-related static configuration, and runs a PTP-driven state machine to start, stop, and recover the TAS engine.

## Important APIs/Data Structures

- `sja1105_init_scheduling()` rebuilds schedule, schedule-entry-points, schedule-params, and schedule-entry-points-params tables from current taprio and VL gate state.
- `sja1105_setup_tc_taprio()` is the DSA `setup_tc` entry point for taprio replace/destroy operations.
- `sja1105_gating_check_conflicts()` checks the global VL gate schedule against per-port taprio schedules.
- `sja1105_tas_setup()` initializes TAS state and the gate list, while `sja1105_tas_teardown()` cancels work and frees taprio offloads.
- `sja1105_tas_clockstep()` and `sja1105_tas_adjfreq()` notify TAS about PTP clock changes.
- Internal helpers include `sja1105_tas_set_runtime_params()`, `sja1105_tas_check_conflicts()`, `sja1105_tas_check_running()`, `sja1105_tas_adjust_drift()`, `sja1105_tas_set_base_time()`, `sja1105_tas_start()`, `sja1105_tas_stop()`, and `sja1105_tas_state_machine()`.
- State is stored in `struct sja1105_tas_data`, `struct sja1105_gating_config`, and per-port `tc_taprio_qopt_offload` pointers.

## Control Flow

- Taprio replacement validates the command, rejects unsupported cycle-time extension, checks each interval against the 200 ns delta granularity and maximum delta, rejects schedule collisions with other ports and VL gates, stores a refcounted offload, rebuilds scheduling tables, and reloads the static config with `SJA1105_SCHEDULING`.
- Taprio destroy frees the stored offload, rebuilds schedule tables, and reloads scheduling.
- `sja1105_init_scheduling()` first recomputes runtime parameters, clears old scheduling tables, dimensions the number of cycles/entries, allocates table storage, then populates per-port subschedules and the global VL gating subschedule.
- The workqueue state machine runs under the PTP lock. It programs drift correction and operational base time when disabled, checks whether a scheduled start has occurred, and stops/restarts when PTP clock steps make the schedule unreliable.
- PTP adjustment notifications set `last_op` and schedule the state machine only when TAS is enabled and not already stably running.

## Dependencies

- Depends on SJA1105 core structures and helpers from `sja1105.h`, including `sja1105_static_config_reload`, `sja1105_ptp_commit`, `__sja1105_ptp_gettimex`, `sja1105_xfer_u32`, and `sja1105_xfer_u64`.
- Uses static config table structs and constants from `sja1105_static_config.h`.
- Consumes Linux traffic-control taprio offload structs and helpers from `<net/pkt_sched.h>`.
- Shares `struct sja1105_gating_config` with the VL implementation.

## Integration Points

- DSA traffic-control setup calls `sja1105_setup_tc_taprio()` for per-port time-aware shaping.
- VL gate offload in `sja1105_vl.c` contributes a global gating subschedule that is merged here.
- PTP clock code calls `sja1105_tas_clockstep()` and `sja1105_tas_adjfreq()` when the clock is stepped or frequency-adjusted.
- Static config reload applies the generated schedule tables to the switch, and PTP command registers actually start/stop the scheduler.

## Risks

- Hardware disallows colliding gate events; the software conflict checks are critical and depend on cycle-time divisibility and exact nanosecond-to-delta conversion.
- Base times across ports/gates must be close enough to fit in hardware delta fields, so mixed schedules can fail with `-ERANGE`.
- Static config reload is not seamless; taprio ADMIN/OPER transitions are approximated by rebuilding and restarting hardware.
- The state machine is sensitive to PTP lock ordering and clock-step notifications. Missing an event can leave TAS stopped or running against the wrong time base.
- Memory allocated during schedule-table rebuilds is partly cleaned up by full static config cleanup on later failure paths, so callers must respect that ownership model.

## Test/Build Signals

- Build signal: enabled only with `CONFIG_NET_DSA_SJA1105_TAS`; stubs in the header cover disabled builds.
- Traffic-control signal: `tc qdisc taprio replace` and delete operations should return clear errors for unsupported extensions, invalid intervals, or collisions.
- Runtime signal: successful reload plus PTP start should move TAS state from disabled to enabled-not-running to running.
- Failure signal: logs about base times too far apart, GCL collisions, TAS not started, or TAS unexpectedly stopped identify scheduling/time-base issues.

