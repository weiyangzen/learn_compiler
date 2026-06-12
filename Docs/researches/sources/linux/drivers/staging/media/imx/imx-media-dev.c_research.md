# Research: sources/linux/drivers/staging/media/imx/imx-media-dev.c

## Purpose

`imx-media-dev.c` is the top-level platform driver for the i.MX5/6 V4L2 media controller. It creates the shared media device, discovers CSI subdevices from device tree, registers the async notifier, wires IPU internal subdevices when CSI devices bind, and creates the mem2mem CSC/scaler after the graph is complete.

## Important APIs and Data Structures

The file uses `struct imx_media_dev` from `imx-media.h` as the central device object. Its notifier callbacks are `imx_media_subdev_bound()` and `imx6_media_probe_complete()`. The platform entry points are `imx_media_probe()` and `imx_media_remove()`, and the compatible string is `fsl,imx-capture-subsystem`.

## Control Flow

Probe calls `imx_media_dev_init()`, then `imx_media_add_of_subdevs()` to add CSI fwnodes from the top-level node's `ports` phandles. It then registers the async notifier with custom callbacks. When a CSI subdevice binds, `imx_media_subdev_bound()` detects IPU CSI group IDs and calls `imx_media_register_ipu_internal_subdevs()` to synchronously register VDIC and IC subdevices and create internal links.

When all async subdevices are complete, `imx6_media_probe_complete()` first delegates to `imx_media_probe_complete()` for common graph finalization and media-device registration. It then creates and registers the IPU IC post-processor mem2mem CSC/scaler under the same media device.

Remove unregisters the mem2mem node if present, unregisters and cleans up the notifier, unregisters synchronous IPU internal subdevices, unregisters the media and V4L2 devices, and cleans up the media device.

## Dependencies

This file depends on Linux platform-driver infrastructure, OF matching, V4L2 async framework, V4L2 events, `media/imx.h` group IDs, and local exported APIs for OF discovery, internal subdevice registration, common media-device setup, and CSC/scaler creation.

## Integration Points

This is the integration root for the i.MX media stack. It coordinates `imx-media-of.c`, `imx-media-dev-common.c`, `imx-media-internal-sd.c`, and `imx-media-csc-scaler.c`. It also depends on CSI subdevices setting `grp_id` correctly so IPU internal subdevices are registered once per IPU.

## Risks

Probe cleanup must mirror partial initialization; failures after `imx_media_probe_complete()` can leave externally visible media devices if later scaler registration fails. The mem2mem scaler is created after the common media device is already registered, so userspace may observe graph changes around probe completion. Internal subdevice registration is triggered by each CSI bind and relies on duplicate-registration guards inside `imx-media-internal-sd.c`.

## Test and Build Signals

Build signals are the platform driver module and all referenced exported helpers resolving. Runtime signals include binding to `fsl,imx-capture-subsystem`, non-empty async notifier waiting list, CSI bind callbacks, successful media device registration, scaler `/dev/video*` registration, and clean remove with notifier, internal subdevices, V4L2 device, and media device all unregistered.
