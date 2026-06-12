# Research: sources/linux/drivers/cpuidle/cpuidle-qcom-spm.c

## Purpose
This Qualcomm driver wires cpuidle to the Subsystem Power Manager (SPM). It registers one DT-backed cpuidle driver per CPU, uses SPM low-power modes for the deeper states, and coordinates with Qualcomm SCM to set warm-boot resume state.

## Important APIs/Data Structures
- `struct cpuidle_qcom_spm_data` embeds a per-CPU `cpuidle_driver` plus a pointer to the associated `spm_driver_data`.
- `qcom_cpu_spc()` selects `PM_SLEEP_MODE_SPC`, enters `cpu_suspend()`, and restores `PM_SLEEP_MODE_STBY` on return.
- `spm_enter_idle_state()` is the cpuidle callback used by both the built-in WFI state and DT-added deeper states.
- `spm_cpuidle_register()` resolves a CPU’s `qcom,saw` phandle, finds the SPM device, clones the driver template, extends it from DT idle-state nodes, and registers it.

## Control Flow
- `qcom_spm_cpuidle_init()` registers a small platform driver and, if any CPU in DT references an available SPM device, instantiates a helper platform device.
- Probe waits for SCM availability, programs the warm boot address, and then tries to register per-CPU cpuidle drivers for every present CPU.
- Runtime deeper-state entry routes through `CPU_PM_CPU_IDLE_ENTER_PARAM()` into `qcom_cpu_spc()`.

## Dependencies
- Qualcomm SCM firmware API.
- Qualcomm SPM driver data from `<soc/qcom/spm.h>`.
- DT idle-state parsing support.
- ARM CPU suspend backend.

## Integration Points
- Enabled by `CONFIG_ARM_QCOM_SPM_CPUIDLE`.
- Connects CPU nodes to SPM controllers via the `qcom,saw` phandle.
- Uses one cpuidle driver per CPU, matching the DT idle-state model used by the generic ARM and PSCI drivers.

## Risks
- The setup path spans multiple devices and firmware layers; missing SCM, missing SPM devices, or bad DT phandles all block registration.
- The code must restore the SPM mode to standby on return because generic ARM code may issue plain WFI later.
- Partial per-CPU registration failures are logged but do not necessarily abort the whole driver, which can lead to uneven CPU coverage.

## Test/Build Signals
- Entered by `device_initcall(qcom_spm_cpuidle_init)`.
- Positive signals are SCM availability, successful warm-boot address setup, and per-CPU cpuidle registration.
- Validation should include DT state parsing, SPM mode restoration, and mixed success/failure registration scenarios.
