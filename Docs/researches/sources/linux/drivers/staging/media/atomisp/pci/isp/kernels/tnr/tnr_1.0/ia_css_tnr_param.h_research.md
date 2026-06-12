# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/tnr/tnr_1.0/ia_css_tnr_param.h

## Purpose
Defines the ISP-facing TNR1 parameter and configuration layouts used to pass temporal noise reduction coefficients and frame-buffer DMA data from host code to firmware.

## Important APIs/Data Structures
`struct sh_css_isp_tnr_params` carries `coef`, `threshold_Y`, and `threshold_C`. `struct ia_css_tnr_configuration` stores `tnr_frames[NUM_VIDEO_TNR_FRAMES]`. `struct sh_css_isp_tnr_isp_config` stores DMA width ratio, frame height, `port_b`, and ISP virtual addresses for the TNR history frames.

## Control Flow
There is no function flow. The structures are populated by host configuration code and consumed by ISP/SP parameter loading.

## Dependencies
Includes `type_support.h`, `sh_css_defs.h`, and `dma.h`; it depends on `NUM_VIDEO_TNR_FRAMES`, `struct dma_port_config`, and `ia_css_ptr`.

## Integration Points
Used by `ia_css_tnr_config()` and by generated ISP configuration blobs for video temporal frame reuse.

## Risks
The arrays must stay aligned with the firmware's expected number of temporal buffers. DMA `width_a_over_b` and frame height must match the allocated frame format or TNR can read/write invalid history data.

## Test/Build Signals
Compile checks catch struct member name drift. Runtime tests need TNR frame allocation, DMA configuration, and multi-frame video processing.
