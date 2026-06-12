# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/clk/gp10b.h

## Purpose
This header defines the GP10B clock object layout and container helper for the common-clock-framework-based Tegra clock implementation.

## Important APIs/Data Structures
`struct gp10b_clk` embeds `struct nvkm_clk`, stores a `gk20a_devfreq` pointer, a `struct clk *`, cached `rate`, and pending `new_rate`. The `gp10b_clk(p)` macro converts from the embedded `nvkm_clk`.

## Control Flow
There is no standalone control flow. The fields are filled in `gp10b_clk_new`, updated by `gp10b_clk_calc`/`gp10b_clk_prog`, and read by devfreq helper dispatch.

## Dependencies
The header assumes definitions for `struct nvkm_clk`, `struct gk20a_devfreq`, `struct clk`, and `container_of` are available from including files.

## Integration Points
`gp10b.c` owns the structure, while `gk20a_devfreq.c` uses the container macro for chipset-specific devfreq lookup.

## Risks
Because this header does not include the declarations it uses, include order matters. Any new user must include it only after the relevant NVKM and clock framework declarations are visible.

## Test/Build Signals
Compile coverage from `gp10b.c` and `gk20a_devfreq.c` is the primary signal. Runtime correctness is reflected by devfreq locating the correct `devfreq` pointer for chipset `0x13b`.
