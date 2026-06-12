# Research: sources/linux/include/uapi/linux/aspeed-video.h

## Purpose
`aspeed-video.h` defines V4L2 user controls and input selection values for the Aspeed video capture engine.

## Important APIs/Data Structures
`enum aspeed_video_input` selects VGA or Graphics CRT Controller input. Controls `V4L2_CID_ASPEED_HQ_MODE` and `V4L2_CID_ASPEED_HQ_JPEG_QUALITY` configure high-quality mode and JPEG quality using the Aspeed V4L2 user-control base.

## Control Flow
Userspace selects the capture input through V4L2 input APIs and uses the Aspeed-specific controls to tune quality before starting video capture.

## Dependencies
The header includes `linux/v4l2-controls.h`.

## Integration Points
It integrates BMC video applications, KVM-over-IP stacks, and V4L2 control handling with the Aspeed video driver.

## Risks
Control values affect bandwidth, latency, and image fidelity. User tools must detect control availability because older kernels or non-Aspeed devices will not expose these IDs.

## Test/Build Signals
Signals include V4L2 control enumeration, set/get control tests for HQ mode and JPEG quality, input switching tests, and streamed-frame validation.
