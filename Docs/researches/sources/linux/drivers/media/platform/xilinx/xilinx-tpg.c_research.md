# Research: sources/linux/drivers/media/platform/xilinx/xilinx-tpg.c

## Purpose
This driver exposes the Xilinx Video Test Pattern Generator as a V4L2 subdevice. It can generate test patterns, optionally pass through an input stream, program pattern-specific controls, and coordinate timing generation through a Xilinx VTC.

## Important APIs/data structures
`struct xtpg_device` embeds `xvip_device`, pads, active/default formats, selected VIP format, Bayer flag, control handler, blanking/pattern controls, streaming state, optional VTC, and optional timing mux GPIO. Key functions include Bayer phase mapping, pattern control range updates, `xtpg_s_stream`, pad format callbacks, `xtpg_s_ctrl`, OF parsing, PM suspend/resume, probe, and remove. The file defines many TPG registers and custom Xilinx V4L2 controls.

## Control flow
Probe parses graph ports and matching format properties, initializes VIP resources, gets optional timing GPIO and VTC phandle, resets hardware, configures one or two pads, initializes formats from hardware active size, creates controls, sets default control state, logs version, and registers the subdevice. Stream-on writes frame size, starts VTC timing if present, locks controls to choose passthrough vs test-pattern mode, programs Bayer phase and timing mux, then starts the VIP core. Stream-off stops the VIP core, stops VTC, reopens pattern-control ranges, and clears streaming.

## Dependencies
The driver depends on the shared Xilinx VIP helpers, exported VTC APIs, V4L2 controls/subdevice APIs, OF graph format properties, optional GPIO, and `linux/xilinx-v4l2-controls.h`. `CONFIG_VIDEO_XILINX_TPG` selects `VIDEO_XILINX_VTC`.

## Integration points
As a media subdevice, it can be a source-only generator or a two-pad passthrough/test-pattern block in a larger Xilinx media graph. It integrates with VTC via `xvtc_of_get()` and `xvtc_generator_start/stop()`, and with downstream DMA through pad formats and link validation.

## Risks
Input/output DT formats must match. Passthrough is disabled when no sink pad or no input endpoint exists. Switching between passthrough and generated patterns is restricted while streaming by modifying the test-pattern control range. Remove does not call `xvtc_put()` even though probe calls it in one error path; currently `xvtc_put()` is empty, but this is still a lifetime coupling to monitor.

## Test/build signals
Build requires Xilinx VIP and VTC symbols. Runtime signals include subdevice registration for compatible `xlnx,v-tpg-5.0`, controls appearing, correct one/two pad layout, VTC timings programmed from frame size plus blanking controls, and successful stream start/stop in both pattern and passthrough modes.
