# Research: sources/linux/drivers/gpu/drm/rockchip/rockchip_vop_reg.h

## Purpose

This header is the raw register offset catalog for the original Rockchip VOP display controller families. It supplies named offsets for system control, display timing, windows, hardware cursor, post-scaling, interrupts, MMU, AFBC, color conversion, gamma/LUT, and miscellaneous blocks used by `rockchip_vop_reg.c` and the generic VOP driver.

## Important APIs/Data Structures

- The file is macro-only and defines register addresses for RK3288, RK3368, RK3366, RK3399, RK3328, RK3036, RK3126, PX30, RK3188, RK3066, and RK3506 register spaces.
- Common register groups include `*_REG_CFG_DONE`, `*_SYS_CTRL*`, `*_DSP_CTRL*`, `*_WIN*_CTRL*`, `*_WIN*_YRGB_MST`, `*_WIN*_CBR_MST`, `*_WIN*_ACT_INFO`, `*_WIN*_DSP_INFO`, `*_WIN*_DSP_ST`, `*_WIN*_SCL_FACTOR_*`, `*_HWC_*`, `*_DSP_HTOTAL_HS_END`, `*_DSP_HACT_ST_END`, `*_DSP_VTOTAL_VS_END`, and `*_DSP_VACT_ST_END`.
- Advanced blocks include interrupt registers, AFBCD registers, YUV2YUV coefficient registers, MMU registers, LUT addresses, BCSH/HDR conversion registers, and MCU bypass ports.

## Control Flow

The header has no executable control flow. Its macros are consumed by register-descriptor tables in `rockchip_vop_reg.c`; those descriptors are then interpreted by the main VOP driver during modeset, plane update, interrupt handling, and cleanup paths. The "control" effect is indirect: selecting a different `vop_data` table selects different macro offsets for the same logical operation.

## Dependencies

The header depends only on inclusion by C files that understand the VOP register model. It is guarded by `_ROCKCHIP_VOP_REG_H` and does not include other headers. Its names are coupled to the structures in `rockchip_drm_vop.h` and the SoC tables in `rockchip_vop_reg.c`.

## Integration Points

The direct integration point is `rockchip_vop_reg.c`, where these offsets are wrapped in `VOP_REG*` descriptors. Indirect integration is with the generic VOP implementation, which uses those descriptors to program display windows, output timing, interrupts, alpha, scaling, AFBC, CSC, and LUT blocks. The macro names also serve as documentation for hardware register layout by SoC.

## Risks

Because these macros encode hardware addresses, any typo or incorrect reuse can redirect writes to unrelated registers. Register layouts differ subtly across SoCs, so visually similar names are not enough to guarantee compatibility. The file also mixes old compact register maps and newer larger maps, increasing the chance of choosing the wrong family prefix in table code.

## Test/Build Signals

Compile-time signals are limited to successful inclusion and valid macro references from `rockchip_vop_reg.c`. Runtime validation requires exercising the VOP driver on supported SoCs and checking that plane updates, modesets, interrupts, AFBC/YUV conversion, LUT programming, and MMU-related paths operate without display corruption or register-access faults.
