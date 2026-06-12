# Research: sources/linux/drivers/media/platform/sunxi/sun6i-csi/sun6i_csi_capture.h

## Purpose
This header declares the sun6i CSI capture video-node state, format metadata, buffer state machine, and capture helper APIs.

## Important APIs/Data Structures
Important definitions include capture width/height bounds, `struct sun6i_csi_capture_format`, `struct sun6i_csi_capture_format_match`, `struct sun6i_csi_capture_state`, and `struct sun6i_csi_capture`. Exported functions provide dimensions/format, find formats, configure capture, update state, handle sync/frame-done events, and set up/clean up the video node.

## Control Flow
Core IRQ code calls `sun6i_csi_capture_frame_done` and `sun6i_csi_capture_sync`. Bridge stream-on calls capture configuration and state update. Core probe calls capture setup depending on ISP topology.

## Dependencies
It depends on V4L2 device types and the shared `struct sun6i_csi_device` forward declaration. The actual state relies on vb2 queues, video devices, media pads, spinlocks, mutexes, and V4L2 formats.

## Integration Points
The header is the public contract between core IRQ handling, bridge stream control, and capture video-device registration.

## Risks
The state machine fields `pending`, `current`, and `complete` require disciplined locking with `state.lock`. The `setup` flag is important in ISP async paths where capture setup may be requested more than once.

## Test/Build Signals
Build signals are consistent prototypes and structure fields across the three sun6i CSI implementation files. Runtime signals include robust cleanup when async registration fails before capture setup completes.
