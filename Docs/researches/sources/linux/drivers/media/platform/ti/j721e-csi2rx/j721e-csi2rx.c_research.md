# Research: sources/linux/drivers/media/platform/ti/j721e-csi2rx/j721e-csi2rx.c

## Purpose
This file implements the TI J721E CSI2RX shim wrapper V4L2 capture driver. It exposes a media-controller video capture node downstream of a Cadence CSI2RX bridge, configures TI shim registers for incoming CSI-2 data, manages DMA-engine transfers into vb2 buffers, and handles media graph registration through an async notifier.

## Important APIs/Data Structures
`struct ti_csi2rx_dev` is the device state: platform device, shim MMIO base, V4L2/media/video objects, async notifier, source subdevice, vb2 queue, mutex, active format, DMA state, sequence counter, and negotiated pixels-per-clock.

`struct ti_csi2rx_fmt` maps V4L2 fourcc to media-bus code, CSI-2 datatype, bits per pixel, and shim data-size encoding. `struct ti_csi2rx_dma` holds the DMA channel, queued buffers, submitted buffers, state enum, lock, and a coherent drain buffer used to clear stale PSI-L endpoint data. `struct ti_csi2rx_buffer` wraps vb2 buffers.

V4L2 ioctls cover querycap, format enumeration, get/try/set format, frame sizes, and standard vb2 buffer operations. File ops use V4L2/vb2 helpers and support read, poll, mmap, and ioctl.

## Control Flow
Probe allocates device state, maps shim registers, initializes the DMA channel and drain buffer, initializes media/V4L2/video objects with a default UYVY 640x480 format, initializes the vb2 queue, registers an async notifier for the `csi-bridge` child fwnode, and populates child platform devices.

Async completion registers the video device, creates an immutable media link from the Cadence CSI2RX bridge source pad to the video sink pad, and registers subdevice nodes.

Format ioctls select entries from `ti_csi2rx_formats`, clamp width/height to 16K-like driver limits, force progressive field, and align width to the PSI-L word size. Link validation checks that upstream subdevice width, height, field, and media-bus code match the selected video-node format.

Stream-on starts the media pipeline, configures shim reset/DMA context/PSI tags, negotiates maximum pixels-per-clock from the bridge, submits the first queued buffer to DMA, marks DMA active, and starts the upstream subdevice stream. DMA callbacks timestamp and complete submitted buffers, start transfers for queued buffers, and transition to idle when no submitted transfers remain. Stream-off stops the media pipeline, clears shim registers, stops the source stream, drains/terminates DMA, and returns remaining buffers as errors.

## Dependencies
This file depends on the DMA engine API, V4L2 core, media-controller core, vb2 DMA-contig, fwnode/platform-device support, MIPI CSI-2 datatype definitions, and Cadence CSI2RX bridge APIs such as `cdns_csi2rx_negotiate_ppc()`.

## Integration Points
The platform driver binds to `ti,j721e-csi2rx-shim`. Its media graph expects a `csi-bridge` fwnode child that corresponds to the upstream Cadence CSI2RX bridge. The shim video entity validates links against that source subdevice and uses DMA channel `"rx0"` for frame capture. `devm_of_platform_populate()` creates child devices under the shim.

## Risks
DMA starvation is explicitly handled with an idle state and drain transaction; if draining times out, the next frame may be partial or bogus. DMA callback logic starts all queued buffers in a loop, so list-state and lock invariants are important. Format support is a fixed one-to-one code/fourcc table; unsupported upstream media-bus codes fail link validation. Multiple-pixels-per-clock shim sizing differs for packed YUV versus other formats and can break capture if negotiated PPC or size encoding is wrong.

## Test/Build Signals
Build with `CONFIG_VIDEO_TI_J721E_CSI2RX`. Runtime validation should show successful DMA channel request, media and video device registration, async notifier completion, media link creation, and `VIDIOC_STREAMON` with completed buffers. Useful tests include format enumeration by mbus code, link validation failure on mismatched upstream format, buffer starvation/restart, and stream-off while data is still present at the PSI-L endpoint.
