# Research: sources/linux/tools/perf/pmu-events/arch/x86/skylakex/uncore-power.json

## Purpose

This JSON file defines Skylake-X power control unit (`PCU`) uncore PMU events. The records expose package power-state residency, thermal and power limiting, frequency transitions, PROCHOT/VR hot throttling, memory phase shedding, and core C-state occupancy.

It is a 25-record event catalog for package-level power and frequency diagnostics rather than core execution profiling.

## Important APIs/Data Structures

The file is a JSON array of event objects using `EventName`, `EventCode`, `UMask`, `Counter`, `Unit`, `PerPkg`, `Experimental`, `BriefDescription`, and optional `PublicDescription`. Every record uses `Unit: "PCU"` and `PerPkg: "1"`, with counters `0,1,2,3`.

Important event groups include `UNC_P_PKG_RESIDENCY_C*_CYCLES` for package C-state residency, `UNC_P_FREQ_*` for frequency-limit and transition cycles, `UNC_P_POWER_STATE_OCCUPANCY.CORES_*` for average core occupancy in C-states, and throttle/thermal events such as `UNC_P_FREQ_MAX_LIMIT_THERMAL_CYCLES`, `UNC_P_FREQ_MAX_POWER_CYCLES`, `UNC_P_PROCHOT_EXTERNAL_CYCLES`, `UNC_P_PROCHOT_INTERNAL_CYCLES`, `UNC_P_VR_HOT_CYCLES`, and `UNC_P_PMAX_THROTTLED_CYCLES`.

`UNC_P_CLOCKTICKS` is the timing base. Its description states that the PCU uses a fixed 1 GHz clock, making this event useful as a wall-time denominator for residency and throttling percentages.

## Control Flow

The file is declarative. Perf's table generator reads each object and produces symbolic event metadata for the Skylake-X PCU uncore PMU. At runtime, selecting a name such as `UNC_P_FREQ_TRANS_CYCLES` causes perf to program a PCU counter with that event's code and optional umask.

Analysis normally pairs cycle-count events with `UNC_P_CLOCKTICKS` to derive residency or limit percentages. Occupancy events can be combined with thresholds or other PCU events to characterize how many cores were in a given state while package-level constraints were active.

## Dependencies

The records depend on Skylake-X PCU uncore event encodings and perf's shared PMU JSON schema. They also depend on the existence of a PCU PMU exposing four generic counters.

The semantic descriptions reference package C-states, frequency selection algorithms, IO P limits, thermal throttling, PROCHOT, VR hot signaling, and memory phase shedding. Correct interpretation therefore depends on platform firmware, power-management policy, and socket/package topology.

## Integration Points

The file integrates with `perf list` and `perf stat` power investigations on Skylake-X. It complements `uncore-memory.json` because memory phase shedding and external PROCHOT can be related to DRAM or memory-controller thermal behavior.

The frequency-limit and residency events provide integration points for performance investigations that need to distinguish CPU pipeline bottlenecks from power-management bottlenecks. `UNC_P_FREQ_TRANS_CYCLES` can be paired with occupancy events to estimate impact during active core residency.

## Risks

All records are marked `Experimental`, so downstream tools should treat names and availability conservatively. PCU events are package-scoped and should not be interpreted as per-thread or per-core samples.

Several events count cycles in a control condition, not direct root causes. For example, a power or thermal upper-limit event identifies the selected limiting condition, while other sensors or firmware state may be needed to explain why the condition occurred. Residency counts exclude transition time according to the descriptions, which matters when comparing them with transition-cycle events.

## Test/Build Signals

The file parsed as a JSON array with 25 records. The unique unit is `PCU`, with common keys `BriefDescription`, `Counter`, `EventCode`, `EventName`, `Experimental`, `PerPkg`, `PublicDescription`, `UMask`, and `Unit`.

Useful validation signals are successful x86 pmu-events generation, `perf list` showing representative names such as `UNC_P_CLOCKTICKS`, `UNC_P_PKG_RESIDENCY_C0_CYCLES`, and `UNC_P_FREQ_TRANS_CYCLES`, and runtime `perf stat` counts on Skylake-X hardware with an exposed PCU PMU.
