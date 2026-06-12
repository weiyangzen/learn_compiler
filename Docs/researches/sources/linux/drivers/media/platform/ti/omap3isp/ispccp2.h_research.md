# Research: sources/linux/drivers/media/platform/ti/omap3isp/ispccp2.h

## Purpose

`ispccp2.h` declares the private interface and state for the OMAP3 ISP CCP2/CSI1 receiver module. It provides pad indexes, graph input/output selections, logical and memory channel configuration containers, and the module lifecycle/ISR prototypes consumed by the rest of the ISP driver.

## Important APIs/Data Structures

- Pad constants `CCP2_PAD_SINK`, `CCP2_PAD_SOURCE`, and `CCP2_PADS_NUM` define a two-pad V4L2 subdevice.
- `enum ccp2_input_entity` tracks whether the CCP2 sink is disconnected, fed by an external sensor/PHY, or fed by the memory-input video node.
- `enum ccp2_output_entity` tracks whether the source is disconnected, forwarded to CCDC, or intended for memory.
- `struct isp_interface_lcx_config` stores logical-channel settings: CRC enable, data start, data size, and media-bus format.
- `struct isp_interface_mem_config` stores LCM memory-channel parameters such as destination port, horizontal/vertical size, and source/destination offsets.
- `struct isp_ccp2_device` is the module state shared between init, streaming, media-link, video-buffer, and ISR paths.
- Declared functions are `omap3isp_ccp2_init()`, `omap3isp_ccp2_cleanup()`, entity register/unregister helpers, and `omap3isp_ccp2_isr()`.

## Control Flow

This header does not implement control flow, but it shapes the flow in `ispccp2.c`. Media link setup updates `input` and `output`; format negotiation updates `formats`; streaming code fills `if_cfg` or `mem_cfg`; video queueing and interrupts use `video_in`, `wait`, `stopping`, and `state`; PHY and regulator fields are configured during module initialization and used during stream start/stop.

## Dependencies

The header includes `<linux/videodev2.h>` and forward-declares `struct isp_device` and `struct isp_csiphy`. It relies on V4L2/media-controller types that are made available through included driver headers in implementation files: `struct v4l2_subdev`, `struct v4l2_mbus_framefmt`, `struct media_pad`, `struct isp_video`, `struct regulator`, `enum isp_pipeline_stream_state`, `wait_queue_head_t`, and `atomic_t`.

## Integration Points

`struct isp_ccp2_device` is embedded in the top-level `struct isp_device` and referenced by the ISP core, media graph setup, video-node registration, and interrupt dispatch. The `phy` pointer connects CCP2 to `ispcsiphy.c`; `video_in` connects it to `ispvideo` buffer handling; `state`, `wait`, and `stopping` connect it to common pipeline stop synchronization.

## Risks

The header exposes only one `output` enum value at a time, while comments and future-facing code mention memory output support that is not implemented in `ispccp2.c`. Any extension to support CCP2 write-to-memory would need to revisit the enum semantics, source format propagation, and `struct isp_interface_mem_config`. Because many member types are not forward-declared here, include-order assumptions matter; moving this header into a different compilation context could require additional declarations or includes.

## Test/Build Signals

A compile build of the OMAP3 ISP driver is the main signal for this header. Useful runtime signals are correct media pads on the "OMAP3 ISP CCP2" subdevice, expected link exclusivity between memory and sensor inputs, initialized `video_in` node for memory input, and interrupt dispatch calling the declared ISR without type mismatches.
