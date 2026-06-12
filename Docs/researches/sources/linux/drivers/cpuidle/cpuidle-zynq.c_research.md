# Research: sources/linux/drivers/cpuidle/cpuidle-zynq.c

## Purpose
Provides the minimal Zynq cpuidle driver with two states: architectural WFI and a placeholder RAM self-refresh state.

## Important APIs/Data Structures
- `ZYNQ_MAX_STATES`: fixed state count of two.
- `zynq_enter_idle()`: deeper-state callback, currently only executes `cpu_do_idle()`.
- `zynq_idle_driver`: static driver describing WFI and `"RAM_SR"`.

## Control Flow
Probe prints a startup message and registers the static driver with the cpuidle core. Runtime entry into the second state goes through `zynq_enter_idle()`, which currently contains a comment placeholder for DDR self-refresh handling and otherwise just idles the CPU.

## Dependencies
Depends only on the cpuidle core, ARM cpuidle support, and the platform-driver framework.

## Integration Points
Integrates through `cpuidle_register()` as a builtin platform driver. There are no DT idle-state bindings, runtime PM hooks, or custom governors in this file.

## Risks
The advertised second state suggests RAM self-refresh, but the implementation does not actually program DDR self-refresh in this file. That mismatch is the main maintenance risk because residency/latency metadata may overstate what the code really does.

## Test/Build Signals
Built as a builtin platform driver named `cpuidle-zynq`. Runtime evidence is limited to the startup `pr_info()` and successful cpuidle registration; platform validation should confirm whether a deeper hardware idle path exists elsewhere or remains unimplemented.
