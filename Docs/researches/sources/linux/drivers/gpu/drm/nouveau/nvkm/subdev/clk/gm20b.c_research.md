# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/clk/gm20b.c

## Purpose
This file implements GM20B Tegra clocking. It builds on GK20A GPCPLL support and adds noise-aware PLL DVFS, fused/calibrated voltage detector parameters, safe transition sequencing, and speedo-based fallback.

## Important APIs/Data Structures
The exported constructor is `gm20b_clk_new`. Important internal structures are `gm20b_pll`, `gm20b_clk_dvfs`, `gm20b_clk_dvfs_params`, and `gm20b_clk`. Static function tables `gm20b_clk_speedo0` and `gm20b_clk` select legacy or noise-aware operation. Key callbacks are `gm20b_clk_calc`, `gm20b_clk_prog`, `gm20b_clk_init`, and `gm20b_clk_fini`.

## Control Flow
Constructor checks Tegra speedo ID: speedo 0 uses legacy GK20A programming, while higher speedos allocate GM20B state, clamp PLL M to NAPLL requirements, initialize fused parameters, and compute safe minimum-voltage frequency. Init exits IDDQ, configures bypass and slide, applies fuse overrides, disables idle slowdown, initializes DVFS, programs the lowest pstate, and starts devfreq. Programming changes DVFS coefficients through a safe intermediate frequency when voltage changes, then slides/programs PLL MNP.

## Dependencies
The file depends on `gk20a` helpers, Tegra fuse reads, voltage subdev data, timer waits, devfreq, and direct MMIO access to GPCPLL/DVFS registers.

## Integration Points
It reuses `gk20a_clk_ctor`, `gk20a_pllg_calc_mnp`, and `gk20a_devfreq_init`. Generic clock `base.c` supplies voltage sequencing before/after `gm20b_clk_prog`, and the GM20B code additionally tracks microvolt-dependent DVFS parameters.

## Risks
DVFS math has several overflow and calibration-sensitive paths. Missing fused parameters fall back to boot-time calibration and are warned as unexpected on production parts. Safe-frequency computation assumes voltage table IDs match pstate voltage IDs.

## Test/Build Signals
Build requires Tegra fuse conditionals, voltage support, and GK20A declarations. Runtime tests should cover speedo 0 fallback, speedo >=1 NAPLL, voltage-up and voltage-down pstate transitions, calibration timeout handling, and devfreq-driven scaling.
