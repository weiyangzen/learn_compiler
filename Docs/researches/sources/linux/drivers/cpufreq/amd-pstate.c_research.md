# Research: sources/linux/drivers/cpufreq/amd-pstate.c

## Purpose
`amd-pstate.c` is the main AMD CPPC-based cpufreq driver. It replaces legacy ACPI P-states with finer-grained performance control for modern AMD processors and supports multiple operating modes: disabled, passive, active/EPP, and guided.

## Important APIs/data structures
- Global driver state:
  - `current_pstate_driver`
  - `amd_pstate_driver`
  - `amd_pstate_epp_driver`
  - `cppc_state`
  - `amd_pstate_prefcore`
  - `dynamic_epp`
- Local helper types:
  - `struct quirk_entry`
  - `enum energy_perf_value_index`
  - `cppc_mode_transition_fn`
- Per-CPU state is `struct amd_cpudata` from `amd-pstate.h`.
- Static-call abstraction lets the driver switch backend implementations:
  - `amd_pstate_get_epp`
  - `amd_pstate_update_perf`
  - `amd_pstate_set_epp`
  - `amd_pstate_cppc_enable`
  - `amd_pstate_init_perf`
- Major hot-path functions:
  - `amd_pstate_update()`
  - `amd_pstate_update_freq()`
  - `amd_pstate_target()`
  - `amd_pstate_fast_switch()`
  - `amd_pstate_adjust_perf()`
- Mode and registration logic:
  - `amd_pstate_register_driver()`
  - `amd_pstate_unregister_driver()`
  - `amd_pstate_update_status()`
  - `mode_state_machine[][]`

## Control flow
- Driver startup begins at `amd_pstate_init()` via `device_initcall()`.
- Initialization gates:
  - vendor must be AMD
  - processor family must support CPPC semantics
  - `_CPC` must be present
  - no other cpufreq driver may already be registered.
- The init path chooses the operating mode from early params or config defaults, applies DMI quirks, switches static-call targets to shared-memory helpers when MSR CPPC is unavailable, optionally detects preferred-core support, then registers either `amd_pstate_driver` or `amd_pstate_epp_driver`.
- `amd_pstate_cpu_init()` is the passive/guided per-policy constructor:
  - resets PERF_CTL
  - allocates `amd_cpudata`
  - reads CPPC capability/perf data
  - computes nominal/max/lowest nonlinear frequencies
  - enables CPPC
  - installs QoS constraints
  - enables fast switching and adjust-perf integration.
- `amd_pstate_epp_cpu_init()` is the active-mode constructor:
  - similar bring-up, but selects policy/EPP defaults instead of target-frequency control
  - can register platform-profile and power-supply notifiers when dynamic EPP is enabled.
- Runtime behavior differs by mode:
  - passive/guided use `target`/`fast_switch` and explicit desired-performance updates
  - active/EPP uses `setpolicy` and EPP-oriented min/max limit programming.
- Mode changes are handled by `amd_pstate_update_status()` under `amd_pstate_driver_lock`, dispatching through `mode_state_machine`.
- Teardown resets CPPC request state toward BIOS defaults, removes QoS/notifier/profile registrations, unregisters the cpufreq driver, and clears global sysfs state.

## Dependencies
- ACPI CPPC library and AMD-specific helpers such as `cppc_get_perf_caps()`, `cppc_set_perf()`, `amd_get_boost_ratio_numerator()`, and `amd_detect_prefcore()`.
- x86 MSR and CPU feature helpers.
- cpufreq core, freq QoS, scheduler ITMT/preferred-core hooks, power-supply notifier APIs, and platform-profile APIs.
- Local dependencies on `amd-pstate.h` and `amd-pstate-trace.h`.

## Integration points
- Exposes two cpufreq drivers:
  - `"amd-pstate"` for passive/guided control
  - `"amd-pstate-epp"` for active/EPP policy mode.
- Exports symbols for the unit-test module and other AMD-specific code:
  - mode string/status helpers
  - energy-performance show/store helpers
  - dynamic-EPP cleanup
  - current attribute lookup.
- Creates a global sysfs group under CPU root: `amd_pstate/status`, `prefcore`, and `dynamic_epp`.
- Per-policy attributes are dynamically built according to current mode and hardware capabilities.
- Emits tracepoints declared in `amd-pstate-trace.h`.

## Risks
- The file contains several distinct state machines at once: hardware backend selection, mode transitions, preferred-core support, floor-performance support, and dynamic EPP. Cross-product bugs are plausible.
- Correctness depends heavily on firmware-reported CPPC data; the driver includes DMI quirks for broken nominal/lowest frequency tables.
- Shared-memory and MSR backends are intended to behave equivalently, but they use different plumbing and failure modes.
- Mode switches re-register cpufreq drivers in place; failures during transition can leave the system temporarily without the previous configuration.
- Several sysfs behaviors are intentionally mode-dependent, so user space must tolerate attributes appearing/disappearing after mode changes.

## Test/build signals
- Build-time signals include `device_initcall`, `early_param("amd_pstate", ...)`, and the dual `cpufreq_driver` registrations.
- Runtime diagnostics are embedded through `pr_warn/pr_err`, trace events, and the exported unit-test module in `amd-pstate-ut.c`.
- The file explicitly supports verification of attribute visibility and mode transitions through exported helpers used by the test module.
