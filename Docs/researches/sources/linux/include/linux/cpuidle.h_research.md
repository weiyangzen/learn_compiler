# Research: sources/linux/include/linux/cpuidle.h

## Purpose
This header defines the generic CPU idle framework ABI for idle devices, idle states, idle drivers, idle governors, registration, state selection, s2idle, and CPU power-management entry wrappers.

## Important APIs/data structures
Key structures are `struct cpuidle_state_usage`, `struct cpuidle_state`, `struct cpuidle_device`, `struct cpuidle_driver`, and `struct cpuidle_governor`. Important APIs include cpuidle register/unregister functions, `cpuidle_select()`, `cpuidle_enter()`, `cpuidle_reflect()`, device enable/disable, deepest-state helpers, s2idle helpers, and governor registration. Macros define state counts, name lengths, disabled bits, state flags, and CPU PM idle entry wrappers.

## Control flow
Drivers register ordered idle states and per-CPU devices. Governors select a state, `cpuidle_enter()` invokes the state's `enter` or s2idle callback, and `cpuidle_reflect()` feeds residency outcomes back to governors. `ct_cpuidle_enter()` and exit helpers adjust IRQ tracing and context tracking around idle sections. CPU PM macros optionally call `cpu_pm_enter()`/`exit()` and context tracking around low-level idle functions.

## Dependencies
It depends on percpu storage, lists, hrtimers, context tracking, CPU PM helpers via macros, and optional architecture coupled-idle support.

## Integration points
The header integrates scheduler idle, architecture idle instructions, suspend-to-idle, timer broadcast, RCU/context tracking, CPU hotplug play-dead support, and thermal idle cooling.

## Risks
Idle callbacks have strict IRQ and RCU expectations, especially `enter_s2idle()`. State arrays must be ordered by decreasing power consumption. Disabled builds return `-ENODEV` or no-op stubs, so callers must handle unavailable cpuidle.

## Test/build signals
Builds with `CONFIG_CPU_IDLE`, suspend, coupled idle, and CPU relax cover major branches. Runtime signals include cpuidle sysfs state accounting, governor selection, s2idle residency, play-dead behavior, and tracing/RCU warnings around idle entry.
