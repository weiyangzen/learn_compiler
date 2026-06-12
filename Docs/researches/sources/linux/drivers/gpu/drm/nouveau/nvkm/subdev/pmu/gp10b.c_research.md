# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/pmu/gp10b.c

## Purpose
Specializes GM20B PMU ACR bootstrapping for GP10B by bootstrapping multiple falcons before falling back to shared PMU construction.

## Important APIs and Data Structures
- Functions/entry points visible in this file: `gp10b_pmu_acr_bootstrap_multiple_falcons`, `gp10b_pmu_new`.
- Static tables/objects visible in this file: `gp10b_pmu_acr`, `gp10b_pmu_fwif`.
- Struct types referenced: `nvfw_falcon_msg`, `nv_pmu_acr_bootstrap_multiple_falcons_msg`, `nvkm_falcon`, `nvkm_pmu`, `nv_pmu_acr_bootstrap_multiple_falcons_cmd`, `nvkm_acr_lsf_func`, `loader_config`, `nvkm_pmu_fwif`, `nvkm_device`.

## Control Flow
- Construction flows through `gp10b_pmu_new`, which passes a local `nvkm_pmu_fwif` table into the common PMU constructor.
- Runtime behavior is mostly indirect through `struct nvkm_pmu_func` callbacks for falcon access, reset/init/fini, interrupts, messaging, ACR bootstrap, and optional power gating.

## Dependencies
- Includes visible in this file: `priv.h`, `subdev/acr.h`, `nvfw/flcn.h`, `nvfw/pmu.h`.
- Configuration symbols visible here: `CONFIG_ARCH_TEGRA_186_SOC`.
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
