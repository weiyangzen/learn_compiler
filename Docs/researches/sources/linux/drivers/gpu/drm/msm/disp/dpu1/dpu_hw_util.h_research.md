# Research: sources/linux/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_util.h

## Purpose
`dpu_hw_util.h` declares common register, scaler, CSC, QoS, MISR, CDP, and clock-control utilities shared by DPU hardware block wrappers.

## Important APIs/Data Structures
`struct dpu_hw_blk_reg_map` stores a block MMIO base and log mask. `struct dpu_hw_blk` is the opaque base for typed wrappers. `struct dpu_hw_scaler3_cfg` and `struct dpu_hw_scaler3_de_cfg` describe QSEED scaler and detail-enhancer programming. `struct dpu_drm_scaler_v2`, `struct dpu_drm_pix_ext_v1`, and `struct dpu_drm_de_v1` mirror user/DRM scaler data. `struct dpu_hw_qos_cfg` carries danger, safe, and CREQ LUT values.

## Control Flow
The header provides macros for register masks, MISR bits, watchdog load calculation, and `DPU_REG_WRITE`/`DPU_REG_READ` wrappers that preserve symbolic register names for logging. Function bodies live in `dpu_hw_util.c`.

## Dependencies
It includes Linux IO/slab helpers, `dpu_hw_mdss.h`, and `dpu_hw_catalog.h`. Its declarations depend on `struct msm_format`, catalog QoS LUTs, and clock-control descriptors available through included headers.

## Integration Points
All listed hardware wrapper implementations use this header for register access and shared programming helpers. Plane and KMS code rely on the exported CSC constants and utility-backed ops.

## Risks
Macros such as `CALCULATE_WD_LOAD_VALUE(fps)` assume nonzero frame rate. The public structs expose hardware-specific fixed sizes, so mismatched component counts or LUT lengths can cause incomplete programming. The opaque `dpu_hw_blk` carries no runtime type checking.

## Test/Build Signals
Compile signals include successful inclusion across DPU hardware wrapper files. Runtime signals include correct debug register logging, scaler/CSC/QoS/MISR programming, and no division or null-pointer faults from utility callers.
