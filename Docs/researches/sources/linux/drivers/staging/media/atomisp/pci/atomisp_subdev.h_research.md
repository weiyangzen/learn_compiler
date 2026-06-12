# Research: sources/linux/drivers/staging/media/atomisp/pci/atomisp_subdev.h

## Purpose
Defines the AtomISP internal V4L2 subdevice model, video output pipe state, CSS parameter cache, and format/selection helper prototypes.

## Important APIs/Data Structures
Key structures are `atomisp_video_pipe`, `atomisp_css_params`, `atomisp_subdev_params`, `atomisp_css_params_with_list`, and `atomisp_sub_device`. The header declares format conversion lookup helpers, pad format/rectangle accessors, entity registration, initialization, cleanup, and pending-event cleanup functions.

## Control Flow
This header has no executable flow. It establishes the state passed among queueing, CSS parameter programming, V4L2 controls, media pads, and streaming code.

## Dependencies
Depends on V4L2 controls/subdev/device headers, videobuf2, `atomisp_common.h`, `atomisp_compat.h`, `atomisp_v4l2.h`, and `ia_css.h`.

## Integration Points
`atomisp_v4l2.c` initializes and registers `atomisp_sub_device`; file operations and ioctl code consume `atomisp_video_pipe`; CSS command paths consume parameter caches and metadata/statistics queues.

## Risks
The structure is broad and lock-sensitive. Comments specify lock ordering for `vb_queue_mutex`, `isp->mutex`, and `isp->lock`; violating that can deadlock or race streaming/buffer state. Duplicate prototypes for `atomisp_find_in_fmt_conv_by_atomisp_in_fmt()` indicate legacy ISP2400/ISP2401 churn.

## Test/Build Signals
Build coverage should catch type drift against V4L2 and CSS headers. Runtime signals are successful media entity registration, queue setup, stream start/stop, per-frame parameter application, and metadata/statistics delivery.
