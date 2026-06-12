# Research: sources/linux/drivers/staging/media/imx/imx-media-vdic.c

## Purpose

`imx-media-vdic.c` implements the IPUv3 VDIC deinterlacer as a V4L2 subdevice. It supports a direct CSI-to-VDIC path for high-motion mode and an indirect memory-to-VDIC path using three IDMAC channels for previous, current, and next fields.

## Important APIs and Data Structures

`struct vdic_priv` stores the IPU and subdevice state, three media pads, VDI and IDMAC resources, active input pad, direct/indirect pipeline operations, current and previous input buffers, field geometry, linked source and sink entities, per-pad formats and frame intervals, optional input video device, control handler, motion mode, and stream count.

`struct vdic_pipeline_ops` abstracts setup/start/stop/disable for direct and indirect paths. Public registration helpers are `imx_media_vdic_register()` and `imx_media_vdic_unregister()`.

## Control Flow

The internal-subdevice registrar calls `imx_media_vdic_register()`, which allocates `vdic_priv`, initializes the subdevice, pads, entity operations, group ID name, lock, and registers the subdevice. The registered callback initializes default YUV IPU formats, frame intervals, active input pad, and the deinterlacing motion control.

Link setup records one active source on either direct or IDMAC sink pad and one downstream subdevice on the source pad. Direct mode requires the source to be a CSI direct pad and later validates that motion is `HIGH_MOTION`. Indirect mode requires a video-device source on the IDMAC sink pad and uses three memory input channels.

Streaming starts only on the first stream user. It selects direct or indirect ops, obtains VDIC and optional IDMAC resources, configures the VDI for UYVY 4:2:2 dimensions and field order, sets the motion mode, prepares direct FSU link or indirect IDMAC channels, enables the VDI, starts channels, and optionally starts the upstream CSI in direct mode. Stop reverses the sequence and releases resources.

Format negotiation forces sink inputs to interlaced fields, bounds width/height to VDIC limits, mirrors sink format to progressive source output, and applies IC-route colorimetry. Frame interval handling doubles the output rate in direct mode because the VDIC outputs progressive frames from interlaced fields.

## Dependencies

The file depends on V4L2 subdev/media-controller APIs, V4L2 controls, IPUv3 VDI/IDMAC/FSU APIs, group and control definitions from `media/imx.h`, and common format/state helpers from `imx-media.h`.

## Integration Points

`imx-media-internal-sd.c` registers VDIC synchronously and creates links from CSI direct pads to VDIC and from VDIC to IC PRP. The indirect path expects an `imx_media_video_dev` source, though its creation is outside this file. Direct streaming coordinates with the upstream CSI subdevice.

## Risks

Direct mode only works in high-motion mode and assumes a specific CSI source pad. Indirect mode requires three coordinated IDMAC channels and correct field-size/stride calculations. Motion control changes are blocked during streaming but link changes and format changes must also be prevented by media pipeline state. Width is capped at 968 pixels, which is lower than other i.MX blocks and can be a userspace surprise.

The inspected subset output includes duplicated `vdic_setup_indirect()` and `vdic_link_setup()` declaration fragments. If present in the actual build file, those are syntax/build blockers.

## Test and Build Signals

Build should verify registration helpers and catch malformed duplicate function declarations. Runtime tests should cover internal subdevice registration, media links, direct high-motion streaming, rejection of direct non-high-motion links, indirect IDMAC resource acquisition and release, format propagation to progressive output, frame interval doubling in direct mode, and clean unregister.
