# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/wb/wb_1.0/ia_css_wb_param.h

## Purpose
Defines the ISP-side white balance parameter block.

## Important APIs/Data Structures
`struct sh_css_isp_wb_params` contains `gain_shift`, `gain_gr`, `gain_r`, `gain_b`, and `gain_gb`, all signed 32-bit CSS integers.

## Control Flow
No functions. The block is populated by `ia_css_wb_encode()` and then transferred to ISP parameter memory.

## Dependencies
Includes `type_support.h` for `s32`.

## Integration Points
Used by WB1 kernel encoding and debug dumps.

## Risks
Field order and width must match the firmware ABI. Gain values are already fitted before storage; consumers should not re-scale them.

## Test/Build Signals
Compile validates the data type. Parameter dump tests should confirm encoded gain names and values.
