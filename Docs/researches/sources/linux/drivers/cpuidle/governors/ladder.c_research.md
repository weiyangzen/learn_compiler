# Research: sources/linux/drivers/cpuidle/governors/ladder.c

## Purpose
Implements the classic ladder governor, which promotes or demotes among idle states using recent residency relative to per-state thresholds.

## Important APIs/Data Structures
- `struct ladder_device_state`: promotion/demotion thresholds plus per-state counters.
- `struct ladder_device`: per-CPU collection of ladder state data.
- `ladder_select_state()`: main selection routine.
- `ladder_enable_device()`: initializes thresholds and chooses the initial state.
- `ladder_reflect()`: updates `last_state_idx`.

## Control Flow
On enable, the governor initializes each state's promotion and demotion thresholds and sets the first usable state as `last_state_idx`. Each selection computes the prior state's effective residency, enforces latency constraints, then either promotes to a deeper state after enough long residencies, demotes after short residencies or disabled/too-slow states, or stays at the current rung. Reflection updates the remembered state after successful entry.

## Dependencies
Depends on cpuidle core accounting fields such as `last_state_idx`, `last_residency_ns`, per-state disable flags, and PM QoS latency requests. It also keys behavior off whether state 0 is polling.

## Integration Points
Registers as a cpuidle governor at `postcore_initcall()` time. It uses no platform-specific hooks; all platform interaction is through generic cpuidle state metadata.

## Risks
The ladder heuristic is history-based and relatively coarse. If driver residency/latency metadata is inaccurate, the governor's promotion and demotion thresholds become misleading. It also assumes the state ordering is from shallow to deep.

## Test/Build Signals
When `tick_nohz_enabled` is false, the governor's rating is boosted above menu. Good validation includes forced latency constraints, disabled deeper states, and workloads that should trigger both promotion and demotion.
