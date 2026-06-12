# Research: sources/linux/drivers/media/platform/nxp/imx8-isi/imx8-isi-core.c

## Purpose

`imx8-isi-core.c` is the central platform driver for the i.MX8 Image Sensor Interface. It owns probe/remove, SoC match data, clock/runtime PM, media and V4L2 device registration, async source binding, crossbar/pipe/video/M2M registration, debugfs startup, and platform-specific capability tables.

## Important APIs/Data Structures

- `struct mxc_isi_async_subdev` wraps `v4l2_async_connection` and records the ISI input port associated with a remote endpoint.
- `mxc_isi_ier_reg` tables describe per-SoC IRQ-enable bit layouts.
- `mxc_isi_set_thd` tables describe panic threshold fields.
- `mxc_isi_plat_data` tables define model, port count, channel count, per-channel register offset, IRQ layout, threshold layout, gasket ops, buffer-active polarity, and DMA address width.
- `mxc_isi_v4l2_init()` and `mxc_isi_v4l2_cleanup()` create and destroy the media graph representation.
- `mxc_isi_probe()` and `mxc_isi_remove()` are the platform-driver lifecycle hooks.
- `mxc_isi_pm_ops` supplies system sleep and runtime PM callbacks.

## Control Flow

Probe allocates `mxc_isi_dev`, stores match data, allocates the pipe array, gets all clocks, maps ISI registers, optionally obtains a gasket syscon regmap, configures a 32-bit or 36-bit DMA mask, enables runtime PM, initializes the crossbar, initializes every pipe, initializes V4L2/media devices, and starts debugfs.

V4L2 initialization sets up `media_device` and `v4l2_device`, registers the crossbar subdev, registers each pipeline subdev and video node, creates immutable crossbar-to-pipe links, registers optional M2M, builds an async notifier from device-tree graph endpoints, and registers the notifier. When a remote subdev binds, the driver creates a device link for PM ordering and creates fwnode links to the corresponding crossbar input pad. When all sources complete, it registers subdev nodes and the media device.

System suspend calls capture video suspend for all pipes, suspends M2M, and then forces runtime suspend. Resume forces runtime resume, resumes all capture pipes, resumes M2M, and returns the last resume error seen. Runtime suspend disables all clocks; runtime resume prepares/enables them.

Remove cleans debugfs, calls pipe cleanup for all pipes, cleans up the crossbar, and tears down the V4L2/media stack.

## Dependencies

- Linux device, clock, OF, platform, syscon/regmap, PM runtime, slab, and module APIs.
- V4L2 async notifier, media device, V4L2 device, and media-controller helpers.
- Internal declarations from `imx8-isi-core.h`.
- Implementations in sibling driver files: crossbar, pipe, video, hardware, gasket, debugfs, and optional M2M.

## Integration Points

- Platform compatibles include `fsl,imx8mn-isi`, `fsl,imx8mp-isi`, `fsl,imx8qm-isi`, `fsl,imx8qxp-isi`, `fsl,imx8ulp-isi`, `fsl,imx91-isi`, `fsl,imx93-isi`, and `fsl,imx95-isi`.
- Device-tree graph endpoints drive async subdev discovery for ISI input ports.
- `fsl,blk-ctrl` supplies the gasket regmap for platforms with gasket operations.
- Pipe/channel counts and register offsets are SoC-specific and come from match data.
- The core exports no public module API but orchestrates all internal subsystems declared in the shared header.

## Risks

- Probe error paths after successful pipe initialization jump to `err_xbar` and do not call `mxc_isi_pipe_cleanup()` for already-initialized pipes.
- Remove calls `mxc_isi_crossbar_cleanup()` before `mxc_isi_v4l2_cleanup()`, while V4L2 cleanup unregisters the crossbar later; entity lifetime ordering deserves scrutiny.
- `dma_set_mask_and_coherent()` return value is ignored, so DMA mask setup failure would not stop probe.
- Async notifier completion registers the media device only after all remotes bind; missing or broken endpoints can prevent user-visible media registration.
- PM resume continues after individual pipe resume errors and returns the last error, which is pragmatic but can leave partial availability.

## Test/Build Signals

- Build requires all mandatory objects in the ISI Makefile and optional objects depending on Kconfig.
- Probe signals include clock discovery, MMIO mapping, gasket lookup where required, crossbar init, pipe init, V4L2/media init, async notifier registration, and debugfs creation.
- Runtime tests should validate media graph creation on each compatible, async source binding, runtime PM clock gating, suspend/resume, 32-bit versus 36-bit DMA SoCs, gasket-backed and gasket-less platforms, and removal/unbind cleanup.
