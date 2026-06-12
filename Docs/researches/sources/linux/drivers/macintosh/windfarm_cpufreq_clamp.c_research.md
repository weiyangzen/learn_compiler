# Research: sources/linux/drivers/macintosh/windfarm_cpufreq_clamp.c

## Purpose
`windfarm_cpufreq_clamp.c` implements a Windfarm control named `cpufreq-clamp` that limits CPU frequency to the minimum when thermal policy code requests clamping. It gives machine-specific Windfarm drivers a uniform actuator for reducing heat without coupling them directly to cpufreq internals.

## Important APIs/Data Structures
The main data is `clamped`, `clamp_control`, `qos_req`, `min_freq`, and `max_freq`. `clamp_ops` implements the Windfarm `wf_control_ops`: `clamp_set()`, `clamp_get()`, `clamp_min()`, and `clamp_max()`. Values are binary: `0` means unclamped and `1` means clamp to the minimum frequency.

## Control Flow
On module init, the driver obtains CPU0's `cpufreq_policy`, captures policy min/max frequencies, installs a `FREQ_QOS_MAX` request initialized to `max_freq`, allocates a `wf_control`, and registers it as `cpufreq-clamp`. `clamp_set()` updates the QoS request to `min_freq` for any nonzero value and to `max_freq` for zero. On exit, it unregisters the control and removes the QoS request.

## Dependencies
The implementation depends on `windfarm.h`, cpufreq policy access, CPU device lookup, and PM QoS frequency constraints. It assumes CPU0 policy information describes the thermal clamp target for the relevant PowerMac system.

## Integration Points
PowerMac policy drivers hold the control with `wf_get_control()` and call `wf_control_set_max()` on failure or overtemperature, then `wf_control_set_min()` when leaving failure mode. The core exposes the control through sysfs as `cpufreq-clamp`.

## Risks
Failure to find CPU0's cpufreq policy defers probing, so Windfarm policies may start without a clamp until the module loads successfully. The clamp uses the max-frequency QoS constraint, so policy changes or hotplug behavior must continue to make `min_freq` and `max_freq` meaningful. The `get_cpu_device(0)` result is only used as an existence check.

## Test/Build Signals
Compile coverage requires cpufreq and PM QoS headers plus Windfarm core symbols. Runtime smoke tests should show a registered `cpufreq-clamp` control and log messages when toggled. Functional validation is that setting the control to `1` updates the policy maximum to CPU0's minimum frequency and clearing it restores the saved maximum.
