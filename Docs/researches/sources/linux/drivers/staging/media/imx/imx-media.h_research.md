# Research: sources/linux/drivers/staging/media/imx/imx-media.h

## Purpose

`imx-media.h` is the shared private header for the i.MX staging media controller drivers. It defines common pad indexes, format metadata, media-device state, video-device wrappers, buffer wrappers, DMA-buffer helpers, and cross-file function prototypes.

## Important APIs and Data Structures

The header defines internal subdevice indexes (`IPU_CSI0`, `IPU_CSI1`, `IPU_VDIC`, `IPU_IC_PRP`, `IPU_IC_PRPENC`, `IPU_IC_PRPVF`) and pad enums for CSI, VDIC, IC PRP, and PRPENC/VF subdevices. `IMX_MEDIA_DEF_PIX_WIDTH`, `IMX_MEDIA_DEF_PIX_HEIGHT`, and `IMX_MEDIA_EOF_TIMEOUT` provide shared defaults.

`struct imx_media_pixfmt` describes a FourCC/media-bus-code family and IPU color-space properties. `enum imx_pixfmt_sel` filters format enumeration. `struct imx_media_buffer` wraps `vb2_v4l2_buffer` with a list node. `struct imx_media_video_dev` is the common video-node wrapper. `struct imx_media_dev` owns the media device, V4L2 device, shared media pipeline, notifier, IPU pointers, mem2mem video node, and synchronous internal subdevice table.

The header also declares all shared helpers from utilities, common media-device setup, FIM, capture, OF discovery, internal subdevice registration, IC, VDIC, and CSC/scaler files.

## Control Flow

This header does not implement a control flow by itself. It defines the contracts used during probe, async binding, graph construction, format negotiation, streaming, and teardown. Inline helpers convert vb2 buffers to `imx_media_buffer`, derive pad video-device lists from `v4l2_subdev::host_priv`, and provide IPU-format lookup wrappers.

## Dependencies

It includes platform-device, V4L2 controls/device/fwnode/subdev, videobuf2 DMA-contiguous, and IPUv3 headers. Any file including this header inherits those dependencies and the media/imx group ID dependency through function prototypes and users.

## Integration Points

Every listed i.MX source file includes this header. It is the ABI between capture, CSI, VDIC, FIM, media-device common code, OF discovery, internal subdevice registration, utilities, and the mem2mem scaler. The pad and subdevice indexes are hard-coded into multiple topology tables and link-setup functions.

## Risks

Changing enum values or structure fields has broad impact because source files rely on numeric pad indexes and subdevice array indexes. `v4l2_subdev::host_priv` is used for pad-video-device lists, so other users of `host_priv` would conflict. The header exposes many cross-module symbols without namespacing beyond `imx_media_`, so prototypes and implementations must remain synchronized.

## Test and Build Signals

Build signals include all source files compiling after any header change and no prototype mismatches. Functional signals include correct pad topology, correct buffer container conversion, successful common format enumeration, capture and mem2mem video-device registration, and proper stream start/stop through shared function declarations.
