# Research: sources/linux/drivers/media/platform/ti/omap3isp/ispcsi2.h

## Purpose

`ispcsi2.h` declares the private data model for the OMAP3 ISP CSI-2 receiver. It defines hardware format IDs, interrupt event masks, context/timing/control configuration structures, media pad constants, output flags, the module state object, and the lifecycle/ISR prototypes used by the ISP core.

## Important APIs/Data Structures

- `enum isp_csi2_pix_formats` names the hardware CSI-2 format IDs used by `csi2_ctx_map_format()`, including RAW10, RAW8 DPCM10, YUV422, and OMAP3630 user-defined mappings.
- `enum isp_csi2_irqevents` and `enum isp_csi2_ctx_irqevents` mirror top-level and context-level interrupt causes.
- `enum isp_csi2_frame_mode` selects immediate or after-FEC frame behavior.
- `struct isp_csi2_ctx_cfg` contains per-context format, DPCM, virtual channel, alpha, data offset, ping/pong addresses, event enables, and enabled state.
- `struct isp_csi2_timing_cfg` represents the `CSI2_TIMING` fields for one I/O complex.
- `struct isp_csi2_ctrl_cfg` represents receiver control fields such as video-port clocking, frame mode, ECC, and interface enable.
- `struct isp_csi2_device` is the full receiver state used by `ispcsi2.c`.

## Control Flow

The header enables a layered control flow: media links set `output` and `ctrl` fields; format negotiation updates `formats`; stream configuration computes `dpcm_decompress`, context format ID, timing, and data offset; queue callbacks write ping/pong addresses; interrupts read context state and advance buffers; lifecycle functions initialize or release the containing subdevice and video node.

## Dependencies

The header includes `<linux/types.h>` and `<linux/videodev2.h>` and forward-declares `struct isp_csiphy`. It depends on V4L2/media types, `struct isp_video`, `struct isp_device`, wait queues, atomics, and `enum isp_pipeline_stream_state` from the broader OMAP3 ISP driver include chain.

## Integration Points

The state object is embedded in the top-level ISP device as CSI2a and CSI2c instances. Its `phy` pointer binds to `struct isp_csiphy` from `ispcsiphy.h`; `video_out` binds to `ispvideo`; `contexts` and `timing` are programmed through `ispreg.h` macros; `output` flags align with media-controller links to CCDC and memory capture.

## Risks

`ISP_CSI2_MAX_CTX_NUM` is `7`, and the context array allocates `MAX + 1`, matching hardware contexts 0..7; loops and callers must preserve that convention. The header allows many context and timing combinations that the implementation does not currently expose through media graph operations. Interrupt enum names resemble register status bits but are distinct from the `ISPCSI2_*` register macros in `ispreg.h`, so mixing them with raw register bits would be error-prone.

## Test/Build Signals

Compile coverage should catch mismatches between this state definition and `ispcsi2.c`. Runtime signals include correct state initialization for CSI2a, optional CSI2c on revision 15.0, context-0 ping/pong address programming, valid output flag transitions from media links, and ISR calls through the declared `omap3isp_csi2_isr()` path.
