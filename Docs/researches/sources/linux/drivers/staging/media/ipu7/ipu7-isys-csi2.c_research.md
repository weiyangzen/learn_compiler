# Research: sources/linux/drivers/staging/media/ipu7/ipu7-isys-csi2.c

## Purpose
This file implements the IPU7 CSI-2 receiver V4L2 subdevice. It registers CSI bridge pads, handles media-bus formats and vertical crop selection, enables and disables CSI receiver hardware and PHY power, forwards subdevice stream operations to the external sensor, emits frame-sync events, and reads remote CSI-2 frame descriptors for virtual-channel/data-type selection.

## Important APIs/Data Structures
- `csi2_supported_codes[]` is the allowed media-bus code list for the receiver.
- `ipu7_isys_csi2_get_link_freq()` resolves the unique remote source pad and asks V4L2 for the link frequency.
- `ipu7_isys_csi2_init()` and `ipu7_isys_csi2_cleanup()` create and remove the V4L2 subdevice.
- `ipu7_isys_csi2_enable_streams()` and `ipu7_isys_csi2_disable_streams()` implement pad stream control.
- `ipu7_isys_csi2_sof_event_by_stream()` queues `V4L2_EVENT_FRAME_SYNC` events using the stream VC as event id.
- `ipu7_isys_csi2_get_remote_desc()` consumes remote `V4L2_MBUS_FRAME_DESC_TYPE_CSI2` entries to determine VC, DT, and queue count.

## Control Flow
Initialization sets `isys`, MMIO base, port, legacy IRQ mask, media entity ops, pad layout, supported codes, and subdevice name before finalizing and registering with `isys->v4l2_dev`. On stream enable, the first active stream powers the CSI PHY, configures GPREG/adaptor registers, enables per-port IRQs, finds the routed sink stream, and calls `v4l2_subdev_enable_streams()` on the upstream sensor. On stream disable, the upstream stream is disabled first, the receiver stream count is decremented, and the PHY and IRQs are shut down when the last stream stops.

## Dependencies
The file depends on V4L2 subdev/media APIs, `ipu7-isys-subdev` helpers for format and routing behavior, `ipu7-isys-csi-phy` for PHY power sequencing, `ipu7-isys-csi2-regs.h` for MMIO offsets and masks, and `ipu7-bus`/`ipu7.h` for hardware variant checks.

## Integration Points
`ipu7-isys.c` registers one CSI2 subdevice per platform port and links each CSI source pad to a video node. `ipu7-isys-video.c` asks this file for remote frame descriptors when assigning VC/DT to a video queue. ISYS interrupt code calls the SOF/EOF helpers and reads the receiver error state collected through the same per-port register layout.

## Risks
Stream masks are reduced to the first set bit up to stream id 63, so multi-stream masks with more than one bit rely on routing conventions rather than full iteration. The stream count is used to gate shared receiver power and IRQ state; mismatched enable/disable calls can leave hardware powered or prematurely disabled. Frame descriptor fallback and VC validation are critical because queue grouping depends on matching the remote VC.

## Test/Build Signals
Build should validate the V4L2 subdev op signatures and register macro use. Runtime signals include successful media graph creation, `VIDIOC_SUBSCRIBE_EVENT` for frame sync/control events, stream enable/disable ordering with the sensor, correct VC/DT extraction from sensors with frame descriptors, and CSI IRQs clearing without repeated errors.
