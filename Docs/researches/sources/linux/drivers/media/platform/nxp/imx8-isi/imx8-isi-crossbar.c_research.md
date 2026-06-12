# Research: sources/linux/drivers/media/platform/nxp/imx8-isi/imx8-isi-crossbar.c

## Purpose

`imx8-isi-crossbar.c` implements the ISI input crossbar V4L2 subdevice. The crossbar routes multiple external pixel-link inputs plus a memory input to ISI channel source pads, propagates bus formats across routes, translates stream enable/disable calls to upstream subdevices, and enables/disables SoC gasket hardware when present.

## Important APIs/Data Structures

- `struct mxc_isi_crossbar` is defined in the shared header and stores the owner `mxc_isi_dev`, pad counts, input enable counters, subdev, and pad array.
- `mxc_isi_crossbar_default_format` seeds routing state with the driver's default UYVY 1920x1080 colorimetry.
- `mxc_isi_crossbar_subdev_pad_ops` implements mbus-code enumeration, get/set format, routing, and streams operations.
- `mxc_isi_crossbar_internal_ops` supplies initial subdev state.
- `mxc_isi_cross_entity_ops` supplies fwnode pad lookup, link validation, and pad interdependency.
- Gasket wrappers call platform `mxc_gasket_ops` using a frame descriptor from the remote subdev and the active sink format.

## Control Flow

Initialization builds a subdev named `crossbar`, marks it as a stream-capable mux entity, allocates sink/source pads, allocates per-input enable counters, marks all sinks as must-connect, initializes media pads, and finalizes subdev state. Default state creates a one-to-one route from each external input to the corresponding pipe, excluding the memory input when there are more ports than channels.

Routing validation forbids N-to-1 stream merging through `V4L2_SUBDEV_ROUTING_NO_N_TO_1` and additionally restricts the memory input to the first pipeline. Format setting rejects active changes while the pad streams, validates sink bus codes through `mxc_isi_bus_format_by_code()`, clamps dimensions, and propagates sink stream formats to routed source streams.

Stream enable on a source pad translates the source stream mask back to a routed sink pad and upstream remote pad, enables the gasket on first use of that input, and calls `v4l2_subdev_enable_streams()` upstream. Stream disable decrements the input enable count and disables the upstream stream plus gasket when the last user releases the input.

## Dependencies

- Linux device, errno, minmax, regmap, slab, and string helpers.
- Media entity and V4L2 subdev stream/routing APIs.
- Shared ISI declarations and format lookup functions from `imx8-isi-core.h`.
- Optional gasket implementations provided through platform data.

## Integration Points

- Core registration calls `mxc_isi_crossbar_init()`, `mxc_isi_crossbar_register()`, and cleanup helpers.
- Core async binding links upstream subdevs to crossbar sink pads.
- Core V4L2 setup creates immutable enabled links from crossbar source pads to pipe sink pads.
- The memory input is represented as the last sink pad and is reserved for the first pipeline.
- Gasket operations are the bridge between media-stream state and SoC-specific block-control registers.

## Risks

- `mxc_isi_crossbar_disable_streams()` decrements `enable_count` without an explicit underflow guard; stream enable/disable imbalance would corrupt accounting.
- The TODO notes that enable counts are per input, not per stream, so multiplexed streams are not fully tracked.
- `media_pad_remote_pad_first()` is assumed to return a connected pad after routing; broken graph setup returns `-EPIPE`.
- Gasket enable requires exactly one frame descriptor entry; sources exposing multiple entries are rejected.
- The memory-input routing rule is enforced in software and must stay aligned with M2M/channel assumptions elsewhere.

## Test/Build Signals

- Build validates use of V4L2 subdev routing and stream APIs.
- Runtime graph tests should verify default 1:1 routing, route updates, memory-input rejection for non-first pipes, format propagation, active-format `-EBUSY`, upstream stream enable/disable, and gasket programming on platforms with gasket ops.
- Media topology inspection should show one sink per port, one memory sink, and one source per ISI channel.
