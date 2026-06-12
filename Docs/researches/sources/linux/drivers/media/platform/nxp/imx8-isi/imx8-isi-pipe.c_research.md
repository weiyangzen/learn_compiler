# Research: sources/linux/drivers/media/platform/nxp/imx8-isi/imx8-isi-pipe.c

## Purpose

This file implements the i.MX8 ISI pipe V4L2 subdevice. It models an ISI processing channel as a two-pad media entity, validates and propagates media bus formats, controls compose/crop rectangles, enables the connected crossbar route, and dispatches frame-start IRQs to the current pipe user.

## Important APIs/Data Structures

- `mxc_isi_bus_formats[]` maps media bus codes to output codes, pad availability, and ISI encoding classes (`MXC_ISI_ENC_YUV`, `RGB`, `RAW`).
- `mxc_isi_bus_format_by_code()` and `mxc_isi_bus_format_by_index()` are exported lookup helpers for bus-code validation and enumeration.
- `struct mxc_isi_pipe` is initialized here with subdev, pads, register base, resource masks, lock, and IRQ callback state.
- `mxc_isi_pipe_subdev_pad_ops` implements `.enum_mbus_code`, `.set_fmt`, `.get_selection`, and `.set_selection`.
- `mxc_isi_pipe_enable()`, `mxc_isi_pipe_disable()`, `mxc_isi_pipe_acquire()`, and `mxc_isi_pipe_release()` are the main integration APIs for capture and M2M users.

## Control Flow

- `mxc_isi_pipe_init()` sets pipe IDs and register offsets, initializes channel resource masks, creates the V4L2 subdev, initializes pads, finalizes subdev state, clears IRQ status, and requests the per-pipe platform IRQ.
- `mxc_isi_pipe_init_state()` seeds sink/source formats and matching compose/crop rectangles with default ISI dimensions and bus codes.
- Sink `set_fmt` validates the requested input bus code, clamps dimensions to chained or unchained maximum width, updates sink compose and source crop, and propagates the transformed output code to the source pad.
- Source `set_fmt` allows RGB/YUV conversion to either 24-bit RGB or YUV output but keeps RAW source codes identical to the sink-derived output.
- Selection operations support compose on the sink and crop on the source, clamping crop inside compose and compose inside the sink format.
- `mxc_isi_pipe_enable()` finds the active crossbar route, reads active subdev format/selection state, programs the ISI channel with input ID, scale, crop, and encoding, enables the channel, then enables the corresponding crossbar stream.
- The IRQ handler clears channel status, invokes the registered frame callback for `CHNL_STS_FRM_STRD`, and logs AXI, panic, overflow, and excessive-overflow conditions.

## Dependencies

- Includes `imx8-isi-core.h` for pipe/channel structures and channel helper APIs, and `imx8-isi-regs.h` for status bits.
- Uses V4L2 subdev active state, media entity pads, crossbar routing helpers, platform IRQ lookup, and videobuf2 busy checks.
- Channel programming and resource ownership are implemented in other ISI files, but this file defines when those helpers are called.

## Integration Points

- Capture video uses `mxc_isi_pipe_acquire()`, `mxc_isi_pipe_enable()`, and the frame IRQ callback to drive buffer completion.
- The M2M node also acquires/releases the pipe and uses the same channel configuration path for memory input.
- The crossbar is the upstream routing authority; pipe enable fails with `-EPIPE` when no route reaches the pipe source.
- The pipe source pad is permanently linked to its capture video node by `imx8-isi-video.c`.

## Risks

- Active-state locking must cover all format/selection reads before channel configuration; stale state can desynchronize hardware and media graph configuration.
- Width limits depend on whether a following pipe can be chained, so off-by-one channel IDs affect maximum frame sizes.
- RAW formats must not be converted; violating that rule would expose media-bus codes the hardware path cannot produce.
- The listed source contains duplicated lines in the `ret` check and compose lookup area, which should be treated as build or review signals.

## Test/Build Signals

- Build signals include successful subdev ops compilation and IRQ registration for every pipe ID.
- Media-controller validation should show one sink and one source pad per pipe and reject invalid crop/compose pad targets.
- Streaming tests should cover unconnected crossbar routes, RGB/YUV conversion, RAW pass-through, downscale-only compose, crop propagation, and chained-width boundary cases.
- IRQ debug output for AXI/overflow conditions is a diagnostic signal during stress or underrun testing.
