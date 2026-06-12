# Research: sources/linux/drivers/media/platform/sunxi/sun6i-csi/sun6i_csi.c

## Purpose
This file is the core platform driver for the Allwinner A31 CSI block. It owns resource acquisition, V4L2/media root device setup, ISP detection, interrupt dispatch, runtime PM, and platform registration.

## Important APIs/Data Structures
Important structures are `struct sun6i_csi_device`, `struct sun6i_csi_v4l2`, and `struct sun6i_csi_variant`. APIs include `devm_regmap_init_mmio_clk`, `clk_set_rate_exclusive`, `devm_request_irq`, `pm_runtime_enable`, `media_device_register`, and `v4l2_device_register`.

## Control Flow
Probe allocates `sun6i_csi_device`, sets up regmap/clocks/reset/IRQ/runtime PM, detects whether an ISP endpoint is present, optionally registers local V4L2/media root devices, sets up the bridge, and sets up capture when no ISP owns the graph. The IRQ reads status and enable registers, resets the CSI on overflow, calls capture frame-done on FD, calls capture sync on VSYNC, and clears interrupt status.

## Dependencies
It depends on register macros from `sun6i_csi_reg.h`, bridge setup from `sun6i_csi_bridge.c`, capture setup and IRQ helpers from `sun6i_csi_capture.c`, and firmware graph endpoints for optional ISP routing.

## Integration Points
When no ISP is available, this driver creates its own media and V4L2 device roots. When an ISP is available, `sun6i_csi_isp_complete` adopts the ISP-provided V4L2/media devices and then registers capture. The IRQ directly integrates hardware events with capture buffer state.

## Risks
Shared IRQ handling must ignore unrelated interrupts and only act when capture is streaming. Overflow recovery toggles the CSI enable bit, which may hide persistent format/bandwidth problems. ISP availability depends on graph endpoint detection and `CONFIG_VIDEO_SUN6I_ISP`.

## Test/Build Signals
Build signals include OF match aliases for A31/A83T/H3/V3s/A64 and successful regmap use. Runtime signals are media device registration, bridge/capture setup, clock rate exclusivity, and stable frame-done/VSYNC interrupt handling under streaming.
