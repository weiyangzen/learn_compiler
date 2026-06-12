# Research: sources/linux/drivers/media/platform/ti/cal/cal.h

## Purpose
This header defines the shared data model, constants, register access helpers, debug macros, and cross-file function declarations for the TI CAL driver. It is the contract between the core platform driver, video-node implementation, and CAMERARX subdevice support.

## Important APIs/Data Structures
The header defines capture limits such as `CAL_MAX_NUM_CONTEXT`, `CAL_NUM_CSI2_PORTS`, DMA width/height bounds, and CAMERARX pad numbering. `struct cal_format_info` records fourcc, media-bus code, bits per pixel, and metadata flag. `struct cal_buffer` wraps a `vb2_v4l2_buffer`; `struct cal_dmaqueue` holds queued, pending, and active buffers plus DMA stop state. `struct cal_camerarx` represents a CSI-2 PHY/subdevice and tracks endpoint nodes, source subdevice, media pads, virtual-channel counters, and enable count. `struct cal_dev` represents the platform device and owns clocks, register base, PHYs, contexts, media device, V4L2 device, notifier, and pixel-processor allocation mask. `struct cal_ctx` represents one capture context with video device, queue, format, DMA context, CSI context, CPORT, virtual channel, datatype, and pixel processor state.

## Control Flow
The header itself has no runtime control flow, but its inline helpers are used heavily. `cal_rx_pad_is_sink()` and `cal_rx_pad_is_source()` classify CAMERARX pads. `cal_read()`, `cal_write()`, `cal_read_field()`, `cal_write_field()`, and `cal_set_field()` centralize memory-mapped register access and bitfield updates. Debug macros route device-, context-, and PHY-scoped messages through the module `cal_debug` level.

## Dependencies
The file includes Linux list, mutex, spinlock, wait queue, IO, bitfield, and V4L2/media/videobuf2 headers. It forward-declares regmap, device, node, and resource types and depends on V4L2 async, subdev, controls, media-device, and videobuf2-v4l2 types.

## Integration Points
Every CAL source file includes this header to share object layout and function prototypes. The declared CAMERARX helpers integrate the PHY subdevice layer with the core driver. The declared context helpers integrate `cal-video.c` stream control with the register programming and interrupt logic in `cal.c`.

## Risks
Object ownership is split: `cal_dev` owns PHYs and contexts, while `cal_ctx` may temporarily reference a PHY selected through media links in MC mode. Locking responsibilities are encoded in comments for `cal_dmaqueue` and `cal_camerarx` virtual-channel fields; misuse can corrupt buffer state or sequence accounting. The forward declaration typo `struct regmap_fied;` is harmless if unused but signals that consumers should rely on included regmap definitions where needed.

## Test/Build Signals
Build health is indicated by all CAL compilation units agreeing on the struct layouts and prototypes. Runtime test signals from users of this header include successful media entity setup, vb2 queue initialization, DMA queue transitions, and correct debug output labels for `ctx%u` and `phy%u`.
