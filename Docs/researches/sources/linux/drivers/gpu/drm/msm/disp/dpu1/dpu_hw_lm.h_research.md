# Research: sources/linux/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_lm.h

## Purpose
`dpu_hw_lm.h` declares the public hardware abstraction for DPU layer mixers. It defines the mixer configuration inputs, the operation table used by higher layers, and the `struct dpu_hw_mixer` object that wraps a mixer catalog entry and register map.

## Important APIs/Data Structures
`struct dpu_hw_mixer_cfg` carries output width, output height, right-mixer split state, and flags. `struct dpu_hw_lm_ops` exposes mixer output, blend configuration, alpha output, v12 blend-stage routing, border color, and MISR operations. `struct dpu_hw_mixer` embeds a generic `dpu_hw_blk`, a `dpu_hw_blk_reg_map`, catalog pointers, ops, and cached mixer config. `to_dpu_hw_mixer()` converts the generic hardware block to the concrete mixer wrapper. `dpu_hw_lm_init()` is the constructor.

## Control Flow
This header does not implement control flow, but it defines the contract followed by `dpu_hw_lm.c`: callers initialize one mixer object per catalog mixer, then invoke ops only after clocks are enabled. Optional callbacks indicate feature or hardware-version availability.

## Dependencies
The header includes `dpu_hw_mdss.h` for enums and colors, and `dpu_hw_util.h` for the register-map and hardware-block types. It refers to catalog types such as `struct dpu_lm_cfg`, `struct dpu_mdp_cfg`, and `struct dpu_ctl_cfg` through included dependencies.

## Integration Points
CRTC/encoder resource setup uses these mixer objects to program output geometry and blending. Plane composition integrates through `struct dpu_hw_stage_cfg` and stage enums. Debug or validation paths can use the MISR callbacks exposed here.

## Risks
Callers must check callback presence because some ops are version-specific. `setup_blendstage` and `clear_all_blendstages` are not available on older hardware. Passing stage IDs outside catalog limits or invoking ops before clocks/MMIO are valid can result in failed programming or bus faults.

## Test/Build Signals
Compile signals include successful inclusion by mixer, resource manager, and CRTC code. Runtime signals include correct callback selection in initialized `dpu_hw_mixer` instances and absence of null callback calls on unsupported hardware.
