# Research: sources/linux/drivers/media/platform/nxp/imx8-isi/imx8-isi-core.h

## Purpose

`imx8-isi-core.h` is the shared internal header for the i.MX8 ISI driver. It defines the driver-wide object model, default formats and limits, platform capability structures, buffer/video/pipe/crossbar/M2M state, gasket operations, and function prototypes used across the ISI source files.

## Important APIs/Data Structures

- Driver constants define pad indexes, image dimension limits, default media-bus/pixel formats, default colorimetry, driver names, and plane count.
- `enum mxc_isi_buf_id`, `enum mxc_isi_encoding`, `enum mxc_isi_input_id`, and `enum mxc_isi_video_type` model buffer slot, pixel encoding class, input source, and video node role.
- `struct mxc_isi_format_info` and `struct mxc_isi_bus_format_info` describe memory and bus formats, hardware format fields, plane layout, subsampling, and encoding.
- `struct mxc_isi_buffer`, `struct mxc_isi_dma_buffer`, and `struct mxc_isi_video` define vb2-backed capture state, discard buffers, queues, controls, and locks.
- `struct mxc_isi_pipe` models a hardware channel and its media subdev, pads, capture video node, channel lock, IRQ handler, resource bitmaps, and chaining state.
- `struct mxc_isi_crossbar` models the input mux subdev with sink/source pads and per-input enable counters.
- `struct mxc_isi_m2m` models optional mem-to-mem state and usage/chaining counts.
- `struct mxc_isi_dev` is the top-level platform state.
- Function prototypes cover crossbar, format lookup, pipe lifecycle, capture video lifecycle, optional M2M, hardware channel control, buffer programming, IRQ handling, and debugfs.

## Control Flow

The header itself has no executable flow, but it defines the contracts for the driver's flow. Core probe initializes `mxc_isi_dev`, crossbar, and pipes. Pipe/video/M2M code uses the prototypes to acquire channels, configure formats, program buffers, enable streams, and release resources. `CONFIG_VIDEO_IMX8_ISI_M2M` selects real M2M declarations or inline no-op stubs, while `CONFIG_DEBUG_FS` selects real debugfs declarations or no-op stubs.

## Dependencies

- Linux list, mutex, spinlock, types, and videodev2 headers.
- Media controller, media entity, V4L2 async, controls, dev, device, subdev, and vb2 headers.
- Forward declarations for `clk_bulk_data`, `dentry`, `device`, `media_intf_devnode`, `regmap`, and `v4l2_m2m_dev`.

## Integration Points

- Included by all ISI implementation files in this driver family.
- Defines `mxc_imx8_gasket_ops` and `mxc_imx93_gasket_ops` externs supplied by `imx8-isi-gasket.c`.
- Prototypes functions implemented in source files not all present in this work item, including pipe, video, and optional M2M implementations.
- Header stubs keep core code buildable when debugfs or M2M is disabled.

## Risks

- Because this header centralizes shared state, changes to struct layout or locking comments can affect multiple subsystems.
- `mxc_isi_pipe` resource fields are protected by `pipe->lock`; callers must respect that contract to avoid channel acquisition/chaining races.
- The optional M2M stubs return success when the feature is disabled, so core code must not assume an actual M2M video node exists.
- Maximum dimensions differ for chained and unchained operation; format validation in other files must enforce the correct limit.
- Several objects mix media graph state, vb2 state, and hardware state, so cleanup ordering is important.

## Test/Build Signals

- A full ISI build validates that all prototypes match their implementations and that optional stubs match call sites.
- `CONFIG_VIDEO_IMX8_ISI_M2M=n` should still build and probe capture-only configurations through inline stubs.
- `CONFIG_DEBUG_FS=n` should remove debugfs code paths without unresolved symbols.
- Runtime tests should stress capture, M2M-enabled builds, channel chaining, format negotiation, controls, and suspend/resume to exercise the shared state model.
