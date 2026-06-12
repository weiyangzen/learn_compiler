# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/vf/vf_1.0/ia_css_vf.host.h

## Purpose
Declares the host interface for VF decimation configuration and downscale calculation.

## Important APIs/Data Structures
Exports `sh_css_vf_downscale_log2()`, `ia_css_vf_config()`, and `ia_css_vf_configure()`. It includes public frame info, binary metadata, VF API types, and VF ISP parameter layouts.

## Control Flow
No executable code. The declared calls support a sequence of calculating downscale, encoding ISP config, and configuring a binary's VF path.

## Dependencies
Depends on `ia_css_frame_public.h`, `ia_css_binary.h`, `ia_css_vf_types.h`, and `ia_css_vf_param.h`.

## Integration Points
Used by binary setup code and any host path that needs VF output dimensions or DMA configuration.

## Risks
Signature drift would break binary selection and parameter configuration. The API assumes callers pass a valid output info when VF output is requested.

## Test/Build Signals
Compilation detects type/signature mismatches. VF output tests should verify that the declared API remains linked and dimension calculations match firmware limits.
