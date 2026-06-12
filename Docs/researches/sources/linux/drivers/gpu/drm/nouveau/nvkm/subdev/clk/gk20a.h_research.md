# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/clk/gk20a.h

## Purpose
This header centralizes GK20A/GM20B GPCPLL register offsets, bit definitions, clock scaling constants, PLL data structures, inline helpers, and shared function declarations.

## Important APIs/Data Structures
Important definitions include `KHZ`, `MHZ`, `MASK`, `GK20A_CLK_GPC_MDIV`, GPCPLL register fields, `struct gk20a_clk_pllg_params`, `struct gk20a_pll`, and `struct gk20a_clk`. It declares the public GK20A PLL and clock callbacks used by GK20A, GM20B, and GP10B-adjacent code.

## Control Flow
This header has no standalone execution flow. Its inline helpers read the enabled state from `GPCPLL_CFG` and compute the low safe NDIV from PLL parameters, minimum VCO, and parent rate.

## Dependencies
The header expects NVKM device/MMIO helpers, `struct nvkm_clk`, `struct nvkm_cstate`, `struct nvkm_clk_func`, `struct gk20a_devfreq`, and common kernel bit macros to be visible via included source context.

## Integration Points
`gk20a.c` implements the declared functions, `gm20b.c` reuses the base PLL logic and register map, and Tegra devfreq stores a `gk20a_devfreq` pointer in `struct gk20a_clk`.

## Risks
The local `MASK(w)` macro uses `1 << w`, so wide shifts would be unsafe if new register fields exceed native int width. Register definitions are tightly coupled to GK20A-family hardware and should not be reused blindly by later chips.

## Test/Build Signals
Compile success across GK20A and GM20B files is the main signal. Runtime confidence comes from correct PLL enable detection, NDIV low computation, and matched register field use during clock init and reclock.
