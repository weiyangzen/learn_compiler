# Research: sources/linux/drivers/cpuidle/dt_idle_states.c

## Purpose
Implements generic parsing of CPU DT idle-state nodes into entries in a `cpuidle_driver` state table.

## Important APIs/Data Structures
- `init_state_node()`: copies timing, naming, flags, and entry callbacks from a DT idle-state node into a `cpuidle_state`.
- `idle_state_valid()`: verifies that a given idle-state index resolves to the same DT node across all CPUs in the driver's mask.
- `dt_init_idle_driver()`: exported parser used by platform cpuidle drivers.

## Control Flow
`dt_init_idle_driver()` chooses the first CPU in the driver mask, iterates its CPU idle-state phandles, requires a matching `of_device_id` entry, skips unavailable nodes, validates that the same state index is uniform across CPUs, and fills each destination `cpuidle_state` starting at `start_idx`. `init_state_node()` binds both `enter` and `enter_s2idle` to the `of_device_id.data` callback, reads wakeup/entry/exit latency and minimum residency properties, copies human-readable names, and sets `CPUIDLE_FLAG_RCU_IDLE` plus optional `CPUIDLE_FLAG_TIMER_STOP`.

## Dependencies
Depends on OF CPU idle-state bindings, cpumasks, and the cpuidle public state structure.

## Integration Points
Platform drivers like the RISC-V SBI backend use this helper so they only need to parse platform-specific state payloads, not the generic bindings. The function also enforces a subsystem-wide assumption that a cpuidle driver's CPUs share the same state layout.

## Risks
Uniform-state validation is strict: a DT mismatch across CPUs aborts parsing entirely. The helper stores callbacks from `of_device_id.data`, so the caller must populate the match table correctly. The code stops at `CPUIDLE_STATE_MAX`, which can truncate overdescribed firmware.

## Test/Build Signals
Exports `dt_init_idle_driver()` as a GPL symbol. Useful validation includes missing latency properties, `local-timer-stop`, unavailable nodes, and multi-CPU DT consistency failures.
