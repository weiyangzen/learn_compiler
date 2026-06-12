# Research: sources/linux/arch/arm/mach-qcom/platsmp.c

## Purpose
Implements ARM secondary-CPU bring-up and hotplug support for several Qualcomm SoC families, using DT-described ACC/SAW blocks and SCM-provided boot addresses.

## Important APIs/Data Structures
- Release/boot helpers are split by hardware style: `scss_release_secondary()`, `cortex_a7_release_secondary()`, `kpssv1_release_secondary()`, and `kpssv2_release_secondary()`.
- `qcom_boot_secondary()` is the common boot wrapper; family-specific `*_boot_secondary()` functions select the right release routine.
- `qcom_smp_prepare_cpus()` programs the SCM cold-boot address and fixes up CPU present masks.
- `qcom_cpu_die()` supplies the hotplug-offline idle loop when `CONFIG_HOTPLUG_CPU` is enabled.
- The file ends by populating `struct smp_operations` instances keyed to compatible strings.

## Control Flow
During SMP setup, `qcom_smp_prepare_cpus()` writes `secondary_startup_arm` as the cold-boot target through `qcom_scm_set_cold_boot_addr()`. On secondary bring-up, the family-specific path walks CPU DT nodes, maps ACC/SAW registers, runs the exact power/reset/unclamp sequence, then `qcom_boot_secondary()` sends the wakeup IPI. Hot-unplugged CPUs fall back to the simple `wfi()` loop in `qcom_cpu_die()`.

## Dependencies
Depends on DT CPU phandles, MMIO access, ARM SMP core helpers, and Qualcomm SCM firmware services. The register sequences are specific to GCC, ACC, and SAW hardware blocks named in the device tree.

## Integration Points
Integrated through ARM `smp_operations` selection using DT compatible strings such as `qcom,msm8226-smp` and the Krait KPSS variants. It is the architecture glue between generic ARM SMP logic and Qualcomm boot hardware.

## Risks
The code relies on precise, undocumented-looking register sequencing and delay values. DT phandle mistakes, missing `qcom,acc`/`qcom,saw` properties, or firmware restrictions can leave secondaries permanently offline.

## Test/Build Signals
Built only for SMP Qualcomm ARM kernels. Runtime signals are successful boot of secondary CPUs, correct CPU hotplug idle behavior, and absence of DT lookup failures in the bring-up logs.
