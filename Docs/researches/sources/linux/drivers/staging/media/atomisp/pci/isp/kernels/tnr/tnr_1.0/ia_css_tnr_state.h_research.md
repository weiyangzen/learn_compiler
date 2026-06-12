# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/tnr/tnr_1.0/ia_css_tnr_state.h

## Purpose
Defines the small DMEM state block used by TNR1 to track which temporal buffer is input and which is output.

## Important APIs/Data Structures
`struct sh_css_isp_tnr_dmem_state` contains `tnr_in_buf_idx` and `tnr_out_buf_idx`, both `u32`.

## Control Flow
No executable flow is present. The state is initialized by host code and then advanced by firmware across frames.

## Dependencies
Only depends on `type_support.h` for fixed-width CSS types.

## Integration Points
Included through `ia_css_tnr.host.h`; used by `ia_css_init_tnr_state()` and by ISP DMEM parameter/state upload paths.

## Risks
Incorrect initialization or stale state can make TNR read the wrong previous frame or overwrite the wrong history buffer. The simple two-index layout must match firmware state expectations exactly.

## Test/Build Signals
Build validates type availability. Runtime signals include stable temporal denoising across frame sequences and clean behavior after stream restart/state reset.
