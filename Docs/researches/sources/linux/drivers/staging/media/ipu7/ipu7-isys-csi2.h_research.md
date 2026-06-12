# Research: sources/linux/drivers/staging/media/ipu7/ipu7-isys-csi2.h

## Purpose
This header defines the CSI-2 receiver object and public interfaces used by the IPU7 ISYS driver. It describes the receiver pad layout, virtual-channel limits, and the relationship between a CSI-2 subdevice, its capture video nodes, and the owning ISYS device.

## Important APIs/Data Structures
- `IPU7_NR_OF_CSI2_VC`, `IPU7_NR_OF_CSI2_SINK_PADS`, `IPU7_NR_OF_CSI2_SRC_PADS`, and pad index macros define graph topology.
- `struct ipu7_isys_csi2` embeds `struct ipu7_isys_subdev`, per-source-pad `struct ipu7_isys_video av[]`, MMIO base, port/lane/mode data, IRQ masks, and stream count.
- `ipu7_isys_subdev_to_csi2()` and `to_ipu7_isys_csi2()` recover the containing receiver from generic subdev wrappers.
- Public prototypes expose link frequency, init/cleanup, SOF/EOF event emission, and remote frame descriptor parsing.

## Control Flow
The header has no direct control flow. It defines the object that is initialized during ISYS probe, referenced during video setup, used by stream-on/off subdev operations, and called from ISR response handling.

## Dependencies
It includes Linux container/type headers and the local `ipu7-isys-subdev.h` and `ipu7-isys-video.h` headers. It forward-declares `ipu7_isys`, CSI2 platform data, and stream types to avoid broader inclusion.

## Integration Points
`ipu7-isys.c` allocates and registers an array of these receivers. Each receiver owns eight capture video nodes and one V4L2 subdevice. `ipu7-isys-video.c` resolves from a remote subdevice to `ipu7_isys_csi2` during stream setup, while the ISR uses the stream's `asd` pointer to locate the receiver for events and error reporting.

## Risks
Pad constants are part of the media graph ABI used across the driver; changing them would break link creation and stream routing. The embedded video-node array size must remain consistent with media link creation loops and queue grouping. `INVALID_VC_ID` is `-1` but stored into some unsigned VC fields elsewhere, so callers must treat it as a sentinel only during initialization.

## Test/Build Signals
Compiler coverage should catch structural mismatch between users of embedded members and prototypes. Runtime graph inspection should show one sink pad and eight source pads per CSI2 receiver, and each source pad should link to a capture video node.
