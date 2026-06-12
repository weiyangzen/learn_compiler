# Research: sources/linux/drivers/media/usb/em28xx/em28xx-v4l.h

## Purpose

This small header defines the internal contract between the em28xx analog video implementation and the VBI queue implementation.

## Important APIs/Data Structures

- `em28xx_start_analog_streaming(struct vb2_queue *vq, unsigned int count)` starts shared analog USB streaming for video or VBI queues.
- `em28xx_stop_vbi_streaming(struct vb2_queue *vq)` stops VBI streaming and releases VBI buffers.
- `em28xx_vbi_qops` exposes the VBI `vb2_ops` table implemented in `em28xx-vbi.c`.

## Control Flow

There is no runtime flow in the header itself. `em28xx-vbi.c` includes it to reference the analog start/stop functions from `em28xx-video.c`, while `em28xx-video.c` includes the VBI queue ops when wiring the VBI `vb2_queue`.

## Dependencies

- Requires videobuf2 declarations for `struct vb2_queue` and `struct vb2_ops`, normally supplied by `em28xx.h` and media headers.
- Depends on `em28xx-video.c` providing the two streaming functions and `em28xx-vbi.c` defining the VBI operations table.

## Integration Points

- Keeps VBI queue code separate from the large analog V4L2 implementation while still sharing the same USB streaming pipeline.
- The exported prototypes let video and VBI queues coordinate `streaming_users`, resource masks, and analog URB lifetime.

## Risks

- Any signature drift between this header and the implementations breaks the build.
- VBI and video share analog USB streaming state; mismatched stop/start behavior can stop URBs for the other active queue.
- Because this header is tiny, adding unrelated declarations here would blur the intended narrow VBI/video boundary.

## Test/Build Signals

- Build success verifies that the VBI ops table and analog streaming functions are consistently declared.
- Runtime VBI capture validates that `em28xx_vbi_qops.start_streaming` reaches `em28xx_start_analog_streaming()` and stop reaches `em28xx_stop_vbi_streaming()`.
