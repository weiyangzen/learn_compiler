# Research: sources/linux/include/uapi/linux/npcm-video.h

## Purpose
This header defines the userspace V4L2 control IDs and enum values for the Nuvoton NPCM video capture driver. It exposes controls for selecting the video capture/differentiation engine mode and for reading the compressed rectangle count produced by the hardware.

## Important APIs/Data Structures
`V4L2_CID_NPCM_CAPTURE_MODE` is a private V4L2 control based at `V4L2_CID_USER_NPCM_BASE + 0`. `enum v4l2_npcm_capture_mode` defines `V4L2_NPCM_CAPTURE_MODE_COMPLETE` and `V4L2_NPCM_CAPTURE_MODE_DIFF`. `V4L2_CID_NPCM_RECT_COUNT` exposes the number of compressed HEXTILE rectangles, using `V4L2_CID_USER_NPCM_BASE + 1`.

## Control Flow
Userspace configures the driver by setting `V4L2_CID_NPCM_CAPTURE_MODE`. Complete mode captures a full frame, while diff mode compares a new frame against the stored frame and updates differentiated frame data. After capture, userspace can query `V4L2_CID_NPCM_RECT_COUNT`; the count is always 1 in complete mode and varies with differentiated regions in diff mode.

## Dependencies
The header includes `<linux/v4l2-controls.h>` for the NPCM control base and V4L2 control namespace. It has no local structs beyond the mode enum.

## Integration Points
The ABI integrates with V4L2 control ioctls such as `VIDIOC_G_CTRL`, `VIDIOC_S_CTRL`, or extended control variants through control IDs. Consumers are media applications or test tools that already speak V4L2 and need NPCM-specific capture behavior.

## Risks
The main risk is semantic rather than structural: userspace must not assume rectangle count has the same meaning in both modes. The control IDs depend on the V4L2 NPCM private base remaining stable. Unsupported mode values should be treated as invalid by driver-side validation.

## Test/Build Signals
Build coverage comes from including this header with V4L2 UAPI headers. Runtime signals include successful V4L2 control enumeration, setting complete and diff modes, and observing `V4L2_CID_NPCM_RECT_COUNT` return 1 in complete mode and mode-appropriate counts in diff mode.
