# Research: sources/linux/drivers/gpu/drm/rockchip/rockchip_drm_vop.h

## Purpose
`rockchip_drm_vop.h` defines the data-driven hardware description and helper constants for legacy Rockchip VOP display controllers. It provides register descriptors, window/modeset/output/interrupt descriptions, AFBC support descriptors, alpha/scaling/dither enums, and scaling helper functions used by VOP implementation and SoC-specific data.

## Important APIs/Data Structures
- `VOP_VERSION`, `VOP_MAJOR`, and `VOP_MINOR` encode and decode legacy VOP IP versions.
- `ROCKCHIP_AFBC_MOD` describes the supported AFBC modifier combination: 16x16, sparse, and YTR.
- `struct vop_reg` describes a register field: mask, offset, shift, write-mask behavior, and relaxed-write flag.
- Hardware-description structs include `vop_afbc`, `vop_modeset`, `vop_output`, `vop_common`, `vop_misc`, `vop_intr`, `vop_scl_regs`, `vop_win_phy`, `vop_win_yuv2yuv_data`, `vop_win_data`, and `vop_data`.
- Interrupt, alpha, scaling, line-buffer, dither, and polarity enums/macros map software concepts to hardware bit encodings.
- Inline scaling helpers calculate fixed-point factors, vertical skip lines, scale mode, and line-buffer mode.
- `extern const struct component_ops vop_component_ops` exposes the VOP component contract.

## Control Flow
The header enables data-driven register programming. SoC data populates `struct vop_data` with register-field layouts and window capabilities. The implementation then uses that data to initialize planes, validate formats/modifiers, calculate scaling, and program only fields present for a specific SoC.

## Dependencies
- Uses DRM fourcc/plane concepts through data format lists and modifiers supplied by SoC data.
- Depends on Linux fixed-width integer and bit helpers indirectly through included kernel headers in users.
- Couples to `rockchip_drm_vop.c`, which interprets every register descriptor and helper enum.

## Integration Points
- VOP implementation consumes all hardware descriptors for MMIO programming, IRQ handling, plane setup, and CRTC timing setup.
- SoC-specific VOP data files provide concrete `vop_data` instances compatible with these descriptors.
- `ROCKCHIP_AFBC_MOD` aligns the framebuffer modifier exposed through plane initialization with the AFBC programming path.

## Risks
- Register descriptors are a compact hardware ABI; bad offset/mask/shift definitions can misprogram display output without compile-time detection.
- The header contains a typo-like `enum sacle_up_mode`; renaming would require coordination with all users.
- Scaling helpers assume source/destination values are valid and rely on higher-level atomic checks to avoid invalid divisions.
- AFBC modifier limitations are documented here; changing the advertised modifier without matching hardware programming would break producers such as Mesa.

## Test/Build Signals
- Compile errors in SoC VOP data tables reveal struct layout or enum changes.
- Runtime plane tests should exercise all advertised formats, modifiers, scaling ratios, mirroring flags, alpha modes, and dither/output modes.
- Hardware validation should compare register dumps against expected `vop_data` field encodings for each supported SoC.
