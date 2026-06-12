# Research: sources/linux/drivers/media/platform/rockchip/rkisp1/rkisp1-isp.c

## Purpose
This file implements the RKISP1 ISP V4L2 subdevice. It handles input/output pad formats and crops, ISP hardware configuration, input mux selection, image-stabilization crop programming, i.MX8MP gasket setup, stream start/stop coordination with upstream sources, frame-sync events, and ISP interrupt handling.

## Important APIs/data structures
Exported APIs are `rkisp1_isp_register()`, `rkisp1_isp_unregister()`, and `rkisp1_isp_isr()`. Runtime state is `struct rkisp1_isp`. Format decisions use `struct rkisp1_mbus_info`; hardware state uses register helpers from `rkisp1-common.h`. The subdev has video sink/source pads plus metadata params sink and stats source pads.

## Control flow
Format setup clamps sink dimensions, validates mbus codes, propagates sink crop to source crop, prevents YUV-to-Bayer conversion, preserves or defaults colorspace fields, and supports CSC metadata on YUV source formats. Stream-on finds the unique upstream source, determines bus type/flags from CSI or async sensor data, resets frame state, locks active subdev state, configures CIF acquisition, mux path, and IS crop, enables clocks and optional gasket, enables ISP, post-configures params for non-Bayer output, then starts the upstream source. Stream-off stops upstream first, masks/synchronizes interrupts, clears state, disables ISP/inform, waits for ISP off, resets MIPI/ISP blocks, and disables gasket when applicable.

## Dependencies
It depends on `rkisp1-common.h`, runtime PM, regmap, iopoll, V4L2 events, and media/subdev APIs. It calls params and stats functions declared in the common header.

## Integration points
`rkisp1-dev.c` registers this subdevice and creates links to CSI/sensors, params, stats, and resizers. `rkisp1-capture.c` starts/stops this ISP subdevice as part of capture pipeline streaming.

## Risks
The local source has a duplicated `switch (sink_fmt->bus_width)` line, likely a compile blocker. Stream ordering is delicate: capture ISR relies on ISP frame sequence, and ISP stop synchronizes both ISP and MI IRQ lines. i.MX8MP gasket setup depends on upstream frame descriptor validity.

## Test/build signals
Tests should cover Bayer pass-through, Bayer-to-YUV, YUV pass-through, parallel/BT656/CSI-2 inputs, crop propagation, frame-sync events, params/stats ISR calls, ISP size/data-loss counters, stop while frame active, and i.MX8MP gasket enable/disable.
