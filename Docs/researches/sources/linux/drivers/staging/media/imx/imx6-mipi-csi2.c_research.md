# Research: sources/linux/drivers/staging/media/imx/imx6-mipi-csi2.c

## Purpose

`imx6-mipi-csi2.c` implements the i.MX6 MIPI CSI-2 receiver bridge as a V4L2 subdevice. It receives CSI-2 D-PHY input from a remote sensor, exposes four virtual-channel source pads, programs the CSI-2 core and CSI2IPU gasket, and starts/stops the upstream sensor with the required D-PHY sequencing.

## Important APIs and Data Structures

`struct csi2_dev` stores the platform device, subdevice, async notifier, five pads, clocks, register base, remote subdevice/pad, lane count, format, stream count, selected upstream source, and source-pad link state. Register offsets and bit masks define the CSI-2 controller, PHY state, PHY test interface, and CSI2IPU gasket.

Important routines include `csi2_enable()`, `csi2_set_lanes()`, `dw_mipi_csi2_phy_write()`, `csi2_dphy_init()`, `csi2_dphy_wait_stopstate()`, `csi2_dphy_wait_clock_lane()`, `csi2ipu_gasket_init()`, `csi2_get_active_lanes()`, `csi2_start()/stop()`, `csi2_s_stream()`, `csi2_link_setup()`, `csi2_async_register()`, `csi2_probe()`, and `csi2_remove()`.

## Control Flow

Probe allocates state, initializes the subdevice with one sink and four source pads, obtains `ref`, `dphy`, and `pix` clocks, maps registers, initializes the mutex, enables the reference and D-PHY clocks, registers an async notifier for the remote endpoint, and registers the subdevice.

Async bound handling locates the remote source pad from fwnode data, stores the remote subdevice and pad, and creates fwnode links to the CSI-2 sink pad. Link setup records the upstream source on the sink pad and per-virtual-channel downstream links on source pads.

Streaming requires a linked upstream source and at least one linked source pad. Start enables the pixel clock, configures the gasket for YUYV if needed, programs D-PHY frequency range from remote `V4L2_CID_LINK_FREQ` or the default 849 Mbps per lane, reads active lane count from remote bus config, deasserts PHY/controller resets, asks the sensor to enter manual LP-11 pre-stream state, waits for stop-state, starts the sensor stream, and waits for an active clock lane. Stop disables upstream streaming, calls `post_streamoff`, asserts resets, and disables the pixel clock.

## Dependencies

This driver depends on platform devices, clocks, MMIO, polling helpers, IRQ headers, OF graph/fwnode parsing, V4L2 async/subdev/media-controller APIs, remote sensor controls, and common i.MX media format initialization.

## Integration Points

The top-level media common code creates links from this CSI-2 bridge to CSI or CSI mux subdevices after async completion. CSI uses upstream bus configuration through the media graph to decide MIPI versus parallel input and virtual-channel handling. Remote sensor drivers must implement compatible fwnode endpoints, optional link-frequency controls, and stream/pre-stream callbacks for robust startup.

## Risks

Startup is sequencing-sensitive. Missing sensor `pre_streamon` support is tolerated, but failure to enter LP-11 is warned as likely to break capture. Lane count from remote bus config must not exceed the local endpoint lane count. The D-PHY frequency table assumes a 27 MHz reference clock. The driver currently mirrors one active format to all pads, so per-virtual-channel format differences are not represented.

The inspected subset output shows a duplicated mask assignment in `csi2_dphy_wait_stopstate()`. That duplicate is probably harmless but should be cleaned if this file is being repaired.

## Test and Build Signals

Build signals include successful OF platform driver compilation and V4L2 async API compatibility. Runtime signals include binding to `fsl,imx6-mipi-csi2`, clock enable/disable balance, remote sensor async binding, media links from sensor to CSI-2 and CSI-2 to CSI/mux, register status logs, successful LP-11 and clock-lane waits, and clean error unwinds from each startup step.
