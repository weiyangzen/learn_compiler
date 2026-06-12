# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/pmu/gk20a.c

## Purpose
Implements GK20A PMU support with Tegra-specific DVFS data collection, work scheduling, and PMU firmware loading hooks.

## Important APIs and Data Structures
- Functions/entry points visible in this file: `gk20a_pmu_dvfs_target`, `gk20a_pmu_dvfs_get_cur_state`, `gk20a_pmu_dvfs_get_target_state`, `gk20a_pmu_dvfs_get_dev_status`, `gk20a_pmu_dvfs_reset_dev_status`, `gk20a_pmu_dvfs_work`, `gk20a_pmu_fini`, `gk20a_pmu_init`, `gk20a_pmu_new`.
- Static tables/objects visible in this file: `gk20a_dvfs_data`, `gk20a_pmu`, `gk20a_pmu_fwif`.
- Struct types referenced: `gk20a_pmu`, `gk20a_pmu_dvfs_data`, `nvkm_pmu`, `nvkm_alarm`, `gk20a_pmu_dvfs_dev_status`, `nvkm_clk`, `nvkm_falcon`, `nvkm_subdev`, `nvkm_device`, `nvkm_timer`, `nvkm_volt`, `nvkm_pmu_func`, `nvkm_pmu_fwif`.

## Control Flow
- Construction flows through `gk20a_pmu_new`, which passes a local `nvkm_pmu_fwif` table into the common PMU constructor.
- Runtime behavior is mostly indirect through `struct nvkm_pmu_func` callbacks for falcon access, reset/init/fini, interrupts, messaging, ACR bootstrap, and optional power gating.

## Dependencies
- Includes visible in this file: `priv.h`, `subdev/clk.h`, `subdev/timer.h`, `subdev/volt.h`.
- Depends on Nouveau PMU/falcon/ACR contracts visible through local includes and the `nvkm_pmu_fwif`/`nvkm_pmu_func` tables.

## Integration Points
- Integrates as a Nouveau PMU subdevice implementation selected by chip-specific constructor symbols.
- Connects PMU firmware/falcon operations to broader GPU initialization, power management, and secure-boot/ACR flows.

## Risks
- PMU code is firmware- and register-order sensitive; an incorrect callback table, falcon binding, or ACR step can prevent firmware boot or power-management features.

## Test and Build Signals
- Build signal is successful compilation/linkage of the chip-specific object selected by its Kbuild/Kconfig path.
- Runtime signal is successful Nouveau subdevice probe plus exercised callbacks for pmu operations without timeout, fault, or warning logs.
