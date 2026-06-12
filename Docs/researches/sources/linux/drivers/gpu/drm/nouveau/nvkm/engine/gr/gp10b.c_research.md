# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/gr/gp10b.c

## Purpose
This file defines the Tegra GP10B Pascal-A graphics variant. It combines GM20B-style ACR descriptor handling with GP100/GM200 common hooks and a small fixed topology.

## Important APIs/Data Structures
Static data includes `gp10b_gr_gpccs_acr`, `gp10b_gr`, and `gp10b_gr_fwif`. The function table selects `gp100_grctx`, `gp100_gr_zbc`, `gpc_nr = 1`, `tpc_nr = 2`, and `ppc_nr = 1`.

## Control Flow
`gp10b_gr_new()` delegates to `gf100_gr_new_()` using `gm200_gr_load()`. FECS uses `gm20b_gr_fecs_acr`, while GPCCS uses a local ACR LSF function with GM20B descriptor write/patch helpers. Common GF100 initialization then applies Pascal-A hooks.

## Dependencies
Dependencies include GF100 common code, GM20B ACR helpers, GM200 firmware loader/MMU/topology helpers, GP100 exception/ZBC hooks, GK104 PPC/scheduler hooks, and Tegra-186 firmware declarations.

## Integration Points
The file integrates Tegra Pascal into the same firmware-interface mechanism as PCI Pascal chips while using GM20B descriptor format. It exposes `PASCAL_A` and `PASCAL_COMPUTE_A` classes.

## Risks
It reuses `gp100_grctx` despite much smaller topology, so topology constants must constrain context generation correctly. Platform firmware availability is conditional on Tegra-186 configuration. Secure boot descriptor compatibility is critical.

## Test/Build Signals
Build validates GM20B helper symbols. Runtime signals include successful FECS/GPCCS signed firmware load, correct one-GPC/two-TPC initialization, and functional Pascal-A class exposure.
