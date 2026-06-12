# Research: sources/linux/drivers/media/platform/renesas/rzv2h-ivc/rzv2h-ivc-subdev.c

## Purpose
This file implements the RZ/V2H(P) IVC media-controller subdevice. It models the IVC block as a two-pad V4L2 subdevice that accepts Bayer media-bus formats on its sink pad and exposes a fixed 20-bit Bayer stream with matching color order on its source pad.

## Important APIs/data structures
The local `rzv2h_ivc_formats[]` table maps 8/10/12/14/16/20-bit Bayer inputs to 20-bit outputs. The main operations are `rzv2h_ivc_enum_mbus_code()`, `rzv2h_ivc_enum_frame_size()`, `rzv2h_ivc_set_fmt()`, `rzv2h_ivc_link_validate()`, `rzv2h_ivc_initialise_subdevice()`, and `rzv2h_ivc_deinit_subdevice()`. It uses `struct rzv2h_ivc` from `rzv2h-ivc.h` for subdev pads, active video format, and device logging.

## Control flow
Subdevice state initializes to 1920x1080 SRGGB16 on the sink and SRGGB20 on the source. Format setting is accepted only on the sink pad, clamps dimensions, defaults invalid codes, and propagates a corresponding 20-bit code to the source. The internal registered callback creates the video device after the subdev joins a V4L2 device. Link validation checks that the connected video output format dimensions and supported mbus code match the sink pad state.

## Dependencies
It depends on V4L2 subdev, media entity, async subdev registration, event subscription helpers, and media-bus format definitions. It calls video-side helpers from `rzv2h-ivc-video.c`.

## Integration points
`rzv2h_ivc_initialise_subdevice()` is called by the device layer, and `rzv2h_ivc_registered()` calls `rzv2h_ivc_init_vdev()`. The immutable link from the video node to the subdevice is created by the video file.

## Risks
The format table in this file must stay aligned with the V4L2 pixel formats supported by the video node. Link validation uses `ivc->format.fmt`, so missing or stale video format state can reject valid media pipelines or allow incompatible ones.

## Test/build signals
Build coverage comes from `CONFIG_VIDEO_RENESAS_RZV2H_IVC` through the enclosing driver. Runtime signals are successful subdev registration, `/dev/v4l-subdev*` pad enumeration, and `media-ctl` link validation failures reporting `-EPIPE` with the debug messages in this file.
