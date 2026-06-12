# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/mc/gp10b.c

## Purpose
Implements GP10B MC initialization and uses GP100 interrupt routing with GK104 reset masks.

## Important APIs/Data Structures
`gp10b_mc_init()` writes all ones to `0x000200` to enable everything and `0x00020c` to leave ELPG. `gp10b_mc` binds GP100 interrupt callbacks/data.

## Control Flow
Constructor calls `nvkm_mc_new_()`. Base init dispatches to `gp10b_mc_init()`, while interrupt and reset behavior come from GP100/GK104 shared tables.

## Dependencies
Depends on `priv.h`, `gp100_mc_intr`, `gp100_mc_intrs`, `gk104_mc_reset`, and `nv04_mc_device`.

## Integration Points
Integrates Tegra GP10B MC with Pascal interrupt behavior and SoC-specific ELPG register setup.

## Risks
ELPG setup is a platform-specific side effect; omitting it can leave engines power-gated. Reusing GK104 reset masks assumes compatible bit assignments.

## Test/Build Signals
Build signal is linkage to GP100 exports. Runtime signal is engines enabled and out of ELPG after MC init.
