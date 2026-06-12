# Research: sources/linux/drivers/media/platform/microchip/microchip-csi2dc.c

## Purpose
This file implements the Microchip CSI2 Demux Controller as a V4L2 subdevice and media bridge. It accepts a serial CSI-2 or parallel/BT.656 input and can expose a parallel video-pipeline output.

## Important APIs/data structures
`struct csi2dc_format` maps media-bus codes to CSI-2 data types. `struct csi2dc_device` owns MMIO base, subdevice, pclk/scck clocks, current format, pads, graph flags, notifier, input subdevice, and remote pad. Subdevice ops provide mbus-code enumeration, get/set format, stream control, and state initialization.

## Control flow
Probe maps registers, acquires clocks, initializes the subdevice, parses OF graph endpoints, initializes pads, powers the hardware to read the version register, enables runtime PM, and registers the subdevice. Async binding records the input subdevice and creates the upstream pad link. Streaming resumes runtime PM, queries bus clock mode, programs video-pipe registers, then starts the input subdevice; stream-off calls the input subdevice and drops runtime PM.

## Dependencies
The driver depends on clocks named `pclk` and `scck`, OF graph endpoints, V4L2 fwnode parsing, media entities, runtime PM, and `microchip,sama7g5-csi2dc` compatible data.

## Integration points
It integrates between a camera/CSI receiver subdevice and downstream media graph consumers. The `video_pipe` flag decides whether a source pad is exposed. The async notifier connects the remote source pad to the CSI2DC sink pad.

## Risks
The mbus-code enumerator contains duplicated `return -EINVAL;` text, and the format search loop advances both through `i++` and `fmt++`, which should be reviewed for skipped entries. If the output endpoint is missing, only the data pipe is available. Stream-on does not unwind runtime PM if the input subdevice `s_stream(true)` call fails.

## Test/build signals
Build requires `CONFIG_VIDEO_MICROCHIP_CSI2DC`. Runtime signals include version logging, subdevice node registration, valid media links, format propagation across sink/source pads, and successful serial and parallel stream-on/off cycles.
