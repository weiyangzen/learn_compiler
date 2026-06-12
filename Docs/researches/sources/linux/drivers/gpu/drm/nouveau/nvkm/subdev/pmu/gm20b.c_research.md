# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/pmu/gm20b.c

## Purpose
Implements GM20B PMU firmware/ACR bootstrapping, WPR initialization, init-message handling, and destructor behavior for Tegra Maxwell GPUs.

## Important APIs and Data Structures
- Functions/entry points visible in this file: `gm20b_pmu_acr_bootstrap_falcon`, `gm20b_pmu_acr_bld_patch`, `gm20b_pmu_acr_bld_write`, `gm20b_pmu_acr_init_wpr_callback`, `gm20b_pmu_acr_init_wpr`, `gm20b_pmu_initmsg`, `gm20b_pmu_recv`, `gm20b_pmu_fini`, `gm20b_pmu_init`, `gm20b_pmu_load`, `gm20b_pmu_new`.
- Static tables/objects visible in this file: `gm20b_pmu_acr`, `gm20b_pmu`, `gm20b_pmu_fwif`.
- Struct types referenced: `nvfw_falcon_msg`, `nv_pmu_acr_bootstrap_falcon_msg`, `nvkm_falcon`, `nvkm_pmu`, `nv_pmu_acr_bootstrap_falcon_cmd`, `nvkm_acr`, `loader_config`, `nvkm_acr_lsfw`, `nv_pmu_args`, `nvkm_acr_lsf_func`, `nv_pmu_acr_init_wpr_region_msg`, `nvkm_subdev`, `nv_pmu_acr_init_wpr_region_cmd`, `nv_pmu_init_msg`, and 3 more.

## Control Flow
- Construction flows through `gm20b_pmu_new`, which passes a local `nvkm_pmu_fwif` table into the common PMU constructor.
- Runtime behavior is mostly indirect through `struct nvkm_pmu_func` callbacks for falcon access, reset/init/fini, interrupts, messaging, ACR bootstrap, and optional power gating.

## Dependencies
- Includes visible in this file: `priv.h`, `core/memory.h`, `subdev/acr.h`, `nvfw/flcn.h`, `nvfw/pmu.h`.
- Configuration symbols visible here: `CONFIG_ARCH_TEGRA_210_SOC`.
- Depends on Nouveau PMU/falcon/ACR contracts visible through local includes and the `nvkm_pmu_fwif`/`nvkm_pmu_func` tables.

## Integration Points
- Integrates as a Nouveau PMU subdevice implementation selected by chip-specific constructor symbols.
- Connects PMU firmware/falcon operations to broader GPU initialization, power management, and secure-boot/ACR flows.

## Risks
- PMU code is firmware- and register-order sensitive; an incorrect callback table, falcon binding, or ACR step can prevent firmware boot or power-management features.
- Message/script paths require exact command ordering and reply handling; failures can look like timeouts rather than obvious build errors.

## Test and Build Signals
- Build signal is successful compilation/linkage of the chip-specific object selected by its Kbuild/Kconfig path.
- Runtime signal is successful Nouveau subdevice probe plus exercised callbacks for pmu operations without timeout, fault, or warning logs.
