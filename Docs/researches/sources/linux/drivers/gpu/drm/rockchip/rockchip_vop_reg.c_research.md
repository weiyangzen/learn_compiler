# Research: sources/linux/drivers/gpu/drm/rockchip/rockchip_vop_reg.c

## Purpose

This file is the register-description and device-match table for the original Rockchip VOP display controller driver. It defines supported pixel formats, framebuffer modifiers, per-window register mappings, scaler registers, output timing registers, interrupt layouts, AFBC/YUV conversion blocks, and SoC data records for many pre-VOP2 display controllers.

## Important APIs/Data Structures

- `_VOP_REG`, `VOP_REG`, `VOP_REG_SYNC`, and `VOP_REG_MASK_SYNC` build `struct vop_reg` descriptors with offset, mask, shift, write-mask, and relaxed-write metadata.
- Format/modifier arrays describe full and lite window capabilities, including linear-only windows and AFBC-capable full windows.
- `struct vop_win_phy`, `struct vop_scl_regs`, `struct vop_scl_extension`, `struct vop_output`, `struct vop_common`, `struct vop_modeset`, `struct vop_intr`, `struct vop_misc`, `struct vop_afbc`, `struct vop_win_yuv2yuv_data`, and `struct vop_data` instances encode hardware layout and features by SoC.
- `vop_driver_dt_match` maps Rockchip compatible strings such as `rockchip,rk3036-vop`, `rockchip,rk3288-vop`, `rockchip,rk3399-vop-big`, `rockchip,px30-vop-big`, and `rockchip,rk3506-vop` to the proper `vop_data`.
- `vop_platform_driver` exposes `probe`/`remove` hooks that register the component with the DRM device.

## Control Flow

There is almost no runtime algorithm in this file. During platform probing, `vop_probe()` verifies an OF node exists and registers `vop_component_ops`; removal unregisters it. After the compatible match selects a `vop_data` table, the main VOP driver uses that table to initialize planes, CRTCs, interrupts, format support, AFBC handling, scaling, timing programming, and output routing.

The register descriptors form the control-flow input for the generic VOP code: when atomic state changes require window enable, address, stride, scaling, alpha, timing, or interrupt programming, the generic code follows pointers in the SoC-specific `vop_data` and writes the corresponding `vop_reg` fields.

## Dependencies

This file depends on `rockchip_drm_vop.h` for data-structure contracts and alpha/scale definitions, `rockchip_vop_reg.h` for raw register offsets, `rockchip_drm_drv.h` for driver integration, Linux component/platform/OF infrastructure, and DRM fourcc/plane/print headers. It is data-driven and delegates actual hardware access to the generic VOP implementation.

## Integration Points

The primary integration point is `vop_component_ops`, which lives outside this file and consumes the matched `vop_data`. Device-tree matching determines whether a board uses small VOP variants, big/lite split variants, AFBC-capable variants, or newer layouts such as PX30/RK3506/RV1126. The file also integrates with DRM format negotiation by publishing per-window format and modifier arrays.

## Risks

The main risk is static table drift from hardware reality. Incorrect offsets, masks, supported formats, interrupt masks, or window arrays can produce bad scanout, broken plane composition, invalid format advertisement, missed vblank/error interrupts, or register writes to the wrong block. Because the file covers many SoCs with reused but not identical layouts, copy/paste mistakes between variants are plausible. The probe path also rejects devices without an OF node, so non-DT use is intentionally unsupported.

## Test/Build Signals

Build coverage comes from compiling the Rockchip DRM VOP driver. Runtime signals include successful component bind for each compatible string, correct DRM plane enumeration, expected format/modifier lists, valid vblank interrupt handling, and visible scanout on affected SoCs. Regression testing should include at least one full-window and one lite-window format path, AFBC-capable RK3399-style paths where available, and mode setting on big/lite VOP variants.
