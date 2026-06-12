# Research: sources/linux/include/linux/rv.h

## Purpose
This header defines Runtime Verification monitor data structures and registration APIs, with optional support for deterministic automata, LTL monitors, hybrid automata, per-task monitor slots, and reactors.

## Important APIs/Data Structures
Core constants include monitor scope IDs and size limits. `struct da_monitor` stores deterministic automaton state. Under LTL config, `struct ltl_monitor` stores Buchi automaton states and atomic propositions, with helpers `rv_ltl_valid_state()` and `rv_ltl_all_atoms_known()`. Under HA config, `struct ha_monitor` extends deterministic state with environment variables and timer storage. `union rv_task_monitor`, `struct rv_reactor`, and `struct rv_monitor` describe monitor storage, reaction handlers, and registered monitors. APIs include `rv_monitoring_on()`, monitor register/unregister, task monitor slot get/put, reactor register/unregister, and `rv_react()`.

## Control Flow
Runtime verification code registers monitors, enables/disables/resets them, and optionally registers reactors for violation responses. Monitor instances update per-object/per-task state as events occur. LTL monitors track possible states and atomic proposition knowledge; HA monitors can use timers for invariant checks.

## Dependencies
When `CONFIG_RV` is enabled, the header depends on array size helpers, bit operations, lists, types, timers/hrtimers through HA fields, and debugfs dentries through monitor roots. Optional sections depend on `CONFIG_RV_LTL_MONITOR`, `CONFIG_RV_HA_MONITOR`, and `CONFIG_RV_REACTORS`.

## Integration Points
Trace/runtime-verification infrastructure under `kernel/trace/rv` registers monitors described here. Per-task monitoring integrates with task storage slots. Reactors integrate monitor violations with reporting or mitigation callbacks.

## Risks
Most definitions disappear when `CONFIG_RV` is disabled, so users must be config-gated. LTL monitor bitset limits are fixed at 32 atoms/states. Reactor callbacks are varargs-style and must preserve formatting safety.

## Test/Build Signals
Build with `CONFIG_RV` and each optional monitor/reactor config. Runtime tests should cover monitor registration, enable/disable/reset, LTL unknown-to-known atom transitions, invalid state detection, HA timer modes, per-task slot allocation, and reactor invocation.
