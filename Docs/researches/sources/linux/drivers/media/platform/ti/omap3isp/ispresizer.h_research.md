# Research: sources/linux/drivers/media/platform/ti/omap3isp/ispresizer.h

## Purpose
`ispresizer.h` declares the OMAP3 ISP resizer module interface and its core state container. It is the contract between the resizer implementation, the ISP core, and the generic ISP video queue layer.

## Important APIs/Data Structures
`struct isprsz_coef` stores the four fixed coefficient arrays for horizontal/vertical 4-tap and 7-tap filtering. `enum resizer_chroma_algo`, `enum resizer_colors_type`, `struct resizer_ratio`, and `struct resizer_luma_yenh` describe hardware-level resizer configuration concepts. `enum resizer_input_entity` tracks whether the resizer reads from no source, a video-port entity, or memory. `struct isp_res_device` owns the subdevice, pads, active formats, two `struct isp_video` nodes, DMA address/crop offset state, active ratios, stream state, stop synchronization, spinlock, and requested/active crop rectangles.

## Control Flow
The header itself has no executable control flow, but it defines the state used by resizer setup, pad negotiation, link setup, streaming, and IRQ processing. The `RESZ_PAD_SINK` and `RESZ_PAD_SOURCE` constants define the pad indexes used throughout format and selection operations.

## Dependencies
It includes kernel spinlock/type definitions and references V4L2/media types through structures supplied by other included ISP headers in users of this header. It forward-declares `struct isp_device` and embeds `struct isp_video`, so it depends on the generic OMAP3 ISP video abstraction.

## Integration Points
The declared functions are consumed by the ISP core to initialize, register, unregister, suspend, resume, query busy state, and dispatch frame-sync/resizer interrupts. The embedded input and output video nodes integrate the resizer with the generic `ispvideo.c` buffering and stream orchestration paths.

## Risks
`struct isp_res_device` mixes user-facing format/crop state with IRQ-time hardware state, so lock discipline around `lock`, `applycrop`, and crop fields is important. Pad indexes are fixed ABI inside the driver; changing them would break link setup and video-node assumptions. The `addr_base` and `crop_offset` fields carry alignment-sensitive memory-mode behavior.

## Test/Build Signals
The main build signal is successful compilation of files that include this header, especially `ispresizer.c` and ISP core code that embeds `struct isp_res_device`. Runtime validation is indirect: resizer entity registration, media-link setup, crop ioctls, and interrupt handling exercise the declared contract.
