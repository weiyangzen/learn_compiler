# Research: sources/linux/drivers/gpu/drm/msm/adreno/a6xx_catalog.c

## Purpose

This file is the large static catalog for newer Adreno generations handled by the A6xx-era driver family. It defines hardware clock-gating tables, protected register ranges, GBIF programming tables, power-up/IFPC/dynamic power-up register lists, and the `adreno_info` match tables for A6xx, A7xx, and A8xx GPUs.

## Important APIs/Data Structures

- `adreno_reglist` arrays such as `a612_hwcg`, `a615_hwcg`, `a620_hwcg`, `a630_hwcg`, `a640_hwcg`, `a650_hwcg`, `a660_hwcg`, `a690_hwcg`, `a702_hwcg`, `a730_hwcg`, `a740_hwcg`, and `a840_gbif` provide register/value programming tables.
- Protect arrays (`a630_protect_regs`, `a650_protect_regs`, `a660_protect_regs`, `a690_protect_regs`, `a730_protect_regs`, `x285_protect_regs`, `a840_protect_regs`) define CP access-protection ranges using `A6XX_PROTECT_*` macros.
- `DECLARE_ADRENO_PROTECT()` and `DECLARE_ADRENO_REGLIST_LIST()` wrap raw arrays with count metadata consumed by generation code.
- `adreno_reglist_pipe` arrays provide pipe-targeted non-context and dynamic power-up programming for A7xx/A8xx-era hardware.
- `a6xx_gpus[]`, `a7xx_gpus[]`, and `a8xx_gpus[]` define chip IDs, family values, firmware names, GMEM sizes, quirks, function tables, zap firmware, speedbins, preempt record sizes, and embedded `struct a6xx_info` feature/config data.
- `__build_asserts()` enforces protect-table count limits at compile time.

## Control Flow

The file contains static data and declaration macros, not active runtime logic. Probe-time catalog matching selects an `adreno_info` entry, and A6xx/A7xx/A8xx implementation code consumes its embedded `a6xx_info` to choose HWCG, protect, GBIF, GMU CGC mode, GMU chip ID, prim FIFO thresholds, BCM bandwidth channels, IFPC save/restore lists, power-up lists, and preemption record sizing.

## Dependencies

The file depends on `adreno_gpu.h`, `a6xx_gpu.h`, `a6xx.xml.h`, and `a6xx_gmu.xml.h`. It references function tables implemented outside this file, including `a6xx_gpu_funcs`, `a6xx_gmuwrapper_funcs`, `a7xx_gpu_funcs`, and `a8xx_gpu_funcs`. It also depends on catalog macros for chip IDs, speedbins, reglists, protect lists, and GPU-list declaration.

## Integration Points

The declared GPU lists are consumed by the global Adreno catalog. Firmware strings drive SQE/GMU/AQE/zap firmware loading in the generation implementations. The embedded `a6xx_info` data is a dense integration contract with hardware init, GMU, IFPC, power, and register-protection code. Speedbin tables integrate with OPP selection. BCM entries integrate with interconnect/bandwidth voting. Preempt record sizes for A7xx/A8xx feed newer preemption allocation paths.

## Risks

This catalog has high blast radius: a single incorrect table pointer, firmware name, chip ID, family enum, quirk, protect range, or speedbin mapping can prevent probe, misprogram hardware, expose protected registers, or degrade performance/power. Several entries use machine-specific disambiguation for identical chip IDs; ordering and match criteria matter. Protect table count limits are compile-time checked only for selected tables, while semantic correctness still depends on hardware documentation. The file also carries newer A7xx/A8xx data under A6xx-era infrastructure, increasing the risk that family names and helper expectations diverge.

## Test/Build Signals

Build validation includes successful compilation of all referenced register macros and `BUILD_BUG_ON()` protect count checks. Runtime validation requires catalog matching for each supported chip family, firmware request success, correct GMU/SQE/AQE/zap loading, stable HWCG/protect/GBIF programming, speedbin-to-OPP selection, and suspend/resume or IFPC behavior on devices that declare those lists. Table changes should be tested on the exact SoC/chip ID because many entries are hardware-specific despite sharing helper code.
