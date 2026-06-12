# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/anr/anr_1.0/ia_css_anr_param.h

## Purpose
This header defines the ANR v1 ISP DMEM parameter layout.

## Important APIs/Data Structures
`struct sh_css_isp_anr_params` contains one signed 32-bit `threshold` field.

## Control Flow
No implementation exists. Host encoding writes this struct into binary DMEM when ANR is active.

## Dependencies
It includes `type_support.h`.

## Integration Points
`ia_css_anr_encode()` fills this struct, and `ia_css_isp_params.c` places it at the generated ANR memory offset.

## Risks
The minimal DMEM layout does not represent all public ANR config arrays, so any firmware expecting more fields would break. Layout changes require generated offset/size coordination.

## Test/Build Signals
Build validates structure visibility. Runtime signal is correct threshold transfer to ANR firmware.
