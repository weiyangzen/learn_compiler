# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/vf/vf_1.0/ia_css_vf_param.h

## Purpose
Defines ISP-facing viewfinder decimation parameters, including downscale, enable state, frame info, and DMA port configuration.

## Important APIs/Data Structures
`VFDEC_BITS_PER_PIXEL` aliases `GAMMA_OUTPUT_BITS`. `struct sh_css_isp_vf_isp_config` includes `vf_downscale_bits`, `enable`, `ia_css_frame_sp_info info`, and nested DMA fields `width_a_over_b` and `port_b`.

## Control Flow
No executable flow. Host code fills this struct and the ISP parameter transport copies it to firmware.

## Dependencies
Includes CSS type support, DMA definitions, gamma output bits, frame communication types, and VF API types.

## Integration Points
Produced by `ia_css_vf_config()` and consumed by the generated ISP configuration system.

## Risks
DMA element ratio must be compatible with vector width. Incorrect `enable` or frame SP info can configure a VF path without valid storage.

## Test/Build Signals
Compile confirms included struct availability. Runtime VF tests should inspect DMA setup and output bit depth.
