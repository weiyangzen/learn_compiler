# Research: sources/linux/drivers/cpuidle/Kconfig.arm

## Purpose
This file declares ARM and ARM64-adjacent cpuidle driver options, along with the feature dependencies that determine which platform-specific implementations can be built.

## Important APIs/Data Structures
- `ARM_CPUIDLE` enables the generic DT-backed ARM cpuidle driver.
- `ARM_PSCI_CPUIDLE` and `ARM_PSCI_CPUIDLE_DOMAIN` control PSCI idle support and optional hierarchical PM-domain topology.
- `ARM_BIG_LITTLE_CPUIDLE`, `ARM_CLPS711X_CPUIDLE`, `ARM_HIGHBANK_CPUIDLE`, `ARM_KIRKWOOD_CPUIDLE`, `ARM_AT91_CPUIDLE`, `ARM_EXYNOS_CPUIDLE`, `ARM_MVEBU_V7_CPUIDLE`, `ARM_TEGRA_CPUIDLE`, and `ARM_QCOM_SPM_CPUIDLE` map to concrete source files in this directory.
- Several symbols select helper infrastructure like `DT_IDLE_STATES`, `CPU_IDLE_MULTIPLE_DRIVERS`, `ARCH_NEEDS_CPU_IDLE_COUPLED`, `ARM_CPU_SUSPEND`, `QCOM_SCM`, and `QCOM_SPM`.

## Control Flow
- Selecting a driver symbol in this file controls whether the corresponding object is compiled by `drivers/cpuidle/Makefile`.
- Some options also select hidden framework features so their implementation files can rely on DT idle-state parsing or coupled-idle support without extra user steps.
- `ARM_PSCI_CPUIDLE_DOMAIN` defaults to `y` when PSCI idle is enabled and PM generic domains are available.

## Dependencies
- Guarded by architecture, SoC family, firmware, MMU, SMP, suspend, or `COMPILE_TEST` conditions depending on the driver.
- PSCI-related options depend on `ARM_PSCI_FW` or `ARM_PSCI`.
- Several legacy ARM drivers explicitly exclude `ARM64`.

## Integration Points
- Drives compilation of the ARM cpuidle driver set.
- Encodes important implementation assumptions: for example, `ARM_EXYNOS_CPUIDLE` may select `ARCH_NEEDS_CPU_IDLE_COUPLED`, and `ARM_QCOM_SPM_CPUIDLE` selects DT idle-state parsing plus Qualcomm firmware dependencies.

## Risks
- Feature selections here can implicitly pull in hidden dependencies, so changing a symbol’s selects/dependencies can silently alter framework behavior.
- Because many options allow `COMPILE_TEST`, build success does not guarantee the runtime environment actually supports the driver.

## Test/Build Signals
- The primary signal is whether the matching object file is compiled into `drivers/cpuidle`.
- For PSCI configurations, a complete build should also include `DT_IDLE_STATES` and potentially `DT_IDLE_GENPD` support.
