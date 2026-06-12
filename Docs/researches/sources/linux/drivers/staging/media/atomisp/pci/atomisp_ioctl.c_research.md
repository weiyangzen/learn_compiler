# Research: sources/linux/drivers/staging/media/atomisp/pci/atomisp_ioctl.c

## Purpose
This file implements the AtomISP V4L2 ioctl surface and stream-on/stream-off orchestration. It exposes capture formats, inputs, controls, frame sizes/intervals, buffer queue wrappers, stream parameter handling, CSS statistic allocation, and the video node's `struct v4l2_ioctl_ops`.

## Important APIs/Data Structures
Important exported data and APIs include `atomisp_output_fmts`, `atomisp_get_format_bridge`, `atomisp_get_format_bridge_from_mbus`, `atomisp_pipe_check`, `atomisp_alloc_css_stat_bufs`, `atomisp_start_streaming`, `atomisp_stop_streaming`, and `atomisp_ioctl_ops`.

`ci_v4l2_controls` lists legacy controls handled directly by this file. `atomisp_output_fmts` maps V4L2 pixel formats to media-bus codes, CSS frame formats, bit depths, descriptions, and planar flags. Streaming code uses `struct atomisp_video_pipe`, `struct atomisp_sub_device`, `struct atomisp_device`, vb2 queues, CSS frame/stat buffers, and media-pipeline state.

## Control Flow
Capability/input ioctls report the AtomISP PCI device and enumerate/select currently attached camera inputs. Input selection validates against `isp->input_cnt`, checks whether settings can change, takes the media graph mutex, and calls `atomisp_select_input`.

Format enumeration and try/get/set paths combine AtomISP-supported output formats with current sensor capabilities. Crop-capable sensors get a curated discrete size list bounded by active/native rectangles and padding; other sensors delegate frame size/interval enumeration to the sensor subdev.

`atomisp_alloc_css_stat_bufs` lazily allocates 3A, DIS, and metadata buffers based on current CSS grid and metadata info. Errors free partially allocated lists.

Queue wrappers store per-frame configuration IDs in `reserved2` before `vb2_ioctl_qbuf`, and return exposure/config IDs through `reserved`/`reserved2` after `vb2_ioctl_dqbuf`.

`atomisp_start_streaming` serializes on `isp->mutex`, validates state, repairs current input links, starts the media pipeline, applies a DMA burst workaround, applies pending CSS parameters, starts CSS, marks the subdevice streaming, resets sequence/exposure bookkeeping, handles pending per-frame parameters, queues buffers to CSS, enables SOF IRQs when valid, configures CSI-2 timing, enables DFS AUTO, toggles CSI-ready on newer ISP2401 revisions, and finally starts the sensor subdev stream. If sensor start fails, it stops the already-started pieces.

`atomisp_stop_streaming` calls `atomisp_stop_stream`, which clears streaming, disables SOF IRQs, stops CSS, cleans pending events, stops the sensor when requested, disables CSI-ready, lowers DFS, performs an ISP reset workaround, flushes buffers, recreates CSS streams, and stops the media pipeline.

Controls are handled through direct legacy switch statements, extended-control wrappers, or the subdevice control handler. Private AtomISP ioctls are currently disabled up front in `atomisp_vidioc_default`, making the subsequent switch unreachable unless that guard is changed.

## Dependencies
This file depends on V4L2 ioctl/event/vb2 helpers, PCI config access, AtomISP command functions for format/control/parameter/sensor/pipeline operations, CSS compatibility APIs, CSI-2 timing configuration, device-access/IRQ headers, and DFS/reset helpers defined outside this listed subset.

## Integration Points
`atomisp_fops.c` points `unlocked_ioctl` at `video_ioctl2`, which dispatches to `atomisp_ioctl_ops`. The vb2 operation table in `atomisp_fops.c` calls `atomisp_start_streaming` and `atomisp_stop_streaming`. `atomisp_subdev.c` and command code provide format selection, media graph links, and CSS configuration consumed by these ioctls.

## Risks
Streaming start/stop spans media graph, CSS, CSI, DFS, PCI registers, and sensor subdevs, so partial failure handling is delicate. The use of reserved V4L2 buffer fields for exposure/config metadata is legacy and fragile. Private ioctls are explicitly disabled, which may intentionally break older AtomISP userspace. Frame-size enumeration subtracts padding globals and relies on current sensor rectangles. Stream reset workarounds are hardware-specific and must preserve CSS graph recreation.

## Test/Build Signals
Build requires all V4L2 ioctl and AtomISP command symbols. Runtime signals include correct `v4l2-ctl --all` capability/control output, format enumeration, `S_FMT`/`REQBUFS`/`QBUF`/`STREAMON` success, buffer dequeue with exposure IDs, stream-off without leaks, DFS transitions, and successful recovery after repeated stream cycles.
