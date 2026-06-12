# Research: sources/linux/drivers/gpu/drm/bridge/imx/imx8qxp-pixel-combiner.c

## Purpose

This file implements the i.MX8QM/QXP pixel combiner DRM bridge. It models each pixel-combiner stream as a bridge that forwards a display pipeline to a downstream bridge, configures signal polarity and RGB bypass mode, and resets the hardware through runtime PM.

## Important APIs/Data Structures

- `struct imx8qxp_pc` stores the device, two optional channel bridges, APB clock, and MMIO base.
- `struct imx8qxp_pc_channel` stores one DRM bridge, the parent combiner pointer, and the stream ID.
- Register helpers `imx8qxp_pc_read()`, `imx8qxp_pc_write()`, `imx8qxp_pc_write_set()`, and `imx8qxp_pc_write_clr()` access normal, set, and clear register windows.
- `imx8qxp_pc_bridge_funcs` provides attach, mode validation, mode set, atomic disable, and atomic bus-format negotiation.
- Supported outputs are `MEDIA_BUS_FMT_RGB888_1X36_CPADLO` and `MEDIA_BUS_FMT_RGB666_1X36_CPADLO`; corresponding inputs are 30-bit RGB888 or RGB666 packed forms.

## Control Flow

- `imx8qxp_pc_bridge_probe()` maps the register resource, gets the `apb` clock, enables runtime PM, then iterates available child channel nodes. Each valid child with `reg` 0 or 1 receives a managed bridge and resolves its downstream bridge from port 1 endpoint 0.
- `attach` requires `DRM_BRIDGE_ATTACH_NO_CONNECTOR` and attaches the downstream bridge to the same encoder.
- `mode_set` runtime-resumes the hardware, enables the APB clock, programs HSYNC/VSYNC active-low and data-valid active-high polarity toward the pixel link, masks the first possibly incomplete frame, selects RGB pixel data format for the stream, enables bypass mode, and then disables the APB clock.
- `atomic_disable` only releases the runtime PM reference taken in `mode_set`.
- Runtime suspend enables the APB clock, asserts the full reset bits, disables the clock, and waits briefly; runtime resume deasserts those reset bits.

## Dependencies

- Uses MMIO, APB clocks, runtime PM, OF graph, platform-driver registration, and media bus format definitions.
- Uses DRM bridge atomic helpers and bridge attachment APIs.
- Downstream bridge discovery depends on `of_drm_find_and_get_bridge()`.

## Integration Points

- DT child nodes represent stream channels and must have `reg = <0>` or `reg = <1>`.
- Each channel's output is taken from port 1 endpoint 0 and chained to the next DRM bridge.
- The bridge sits in an i.MX display path between the DC/pixel-link source side and downstream pixel-link or DPI/LVDS conversion blocks.
- Mode validation rejects horizontal active widths above 2560 pixels.

## Risks

- Only RGB bypass is implemented; YUV and true combine/skip modes have register definitions but no active driver path.
- Error handling in `mode_set` logs runtime-PM and APB-clock failures but continues programming registers.
- Probe cleanup only removes channel 0 on certain channel 1 failures, so unusual child ordering could leave less obvious cleanup behavior.
- The runtime PM reference is acquired during `mode_set` and released during `atomic_disable`, which assumes the atomic sequence is balanced.

## Test/Build Signals

- Build signal is successful compilation as a platform driver for `fsl,imx8qm-pixel-combiner` and `fsl,imx8qxp-pixel-combiner`.
- Probe signal is bridge registration for each available child channel and successful downstream bridge lookup.
- Runtime display signal is correct bus-format negotiation from 30-bit input to 36-bit pixel-link output, stable active-low syncs, and first-frame masking.
- Suspend/resume tests should verify the full-reset path and that enabling a mode reprograms bypass and RGB format after reset.
