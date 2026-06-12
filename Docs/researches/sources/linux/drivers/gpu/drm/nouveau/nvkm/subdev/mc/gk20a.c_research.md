# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/mc/gk20a.c

## Purpose
Provides GK20A MC support by reusing GK104 reset/interrupt maps with the common NV50 init and GT215 interrupt implementation.

## Important APIs/Data Structures
The main data is `gk20a_mc`, with constructor `gk20a_mc_new()`.

## Control Flow
Construction is a direct `nvkm_mc_new_()` call. Runtime behavior is inherited from the selected function-table callbacks and GK104 maps.

## Dependencies
Depends on `priv.h`, `gk104_mc_intrs`, `gk104_mc_reset`, `gt215_mc_intr`, `nv50_mc_init`, and `nv04_mc_device`.

## Integration Points
Integrates Tegra GK20A into the same MC abstraction as desktop GK104.

## Risks
Assumes GK104 masks and nonstall interrupt behavior are valid on GK20A. Any Tegra-specific power/reset differences are not represented locally.

## Test/Build Signals
Build signal is linkage to exported GK104 maps. Runtime signal is functional MC init and interrupts on GK20A.
