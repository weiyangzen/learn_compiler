# Research: sources/linux/drivers/media/platform/renesas/rzg2l-cru/rzg2l-core.c

## Purpose

`rzg2l-core.c` is the platform and media-controller core for the Renesas RZ/G2L CRU driver. It probes the hardware instance, sets SoC-specific register maps and operations, registers the DMA/video side, and builds the media graph around the CRU IP subdevice.

## Important APIs/Data Structures

- `struct rzg2l_cru_info` instances (`rzg2l_cru_info`, `rzg3e_cru_info`) describe per-compatible maximum geometry, register offsets, image-converter register, stride support, IRQ handler, interrupt helpers, and FIFO-empty function.
- `rzg2l_cru_group_notify_*()` callbacks manage async binding to the upstream CSI-2 subdevice.
- `rzg2l_cru_media_init()` creates the media device, video sink pad, and async graph parsing state.
- `rzg2l_cru_probe()` and `rzg2l_cru_remove()` are the platform lifecycle entry points.

## Control Flow

Probe allocates `struct rzg2l_cru_dev`, maps MMIO, obtains reset lines and the video clock, selects `struct rzg2l_cru_info` from OF match data, requests the SoC-specific IRQ handler, registers DMA/V4L2 queue state through `rzg2l_cru_dma_register()`, enables runtime PM, and initializes media-controller state. Device tree graph parsing looks for a remote endpoint on port 1, adds it to an async notifier, and registers the notifier if a remote subdevice is pending. When binding completes, the driver registers the CRU IP subdevice, subdev nodes, the CRU video node, and immutable CSI-2-to-IP and IP-to-video media links.

Remove unregisters and cleans the async notifier, video node, media device, mutex, and DMA/V4L2 resources.

## Dependencies

This file depends on platform device APIs, OF graph/fwnode parsing, media controller, V4L2 async notifier, runtime PM, reset and clock providers, and cross-file functions declared in `rzg2l-cru.h`.

## Integration Points

It is the central integration layer for `rzg2l-video.c`, `rzg2l-ip.c`, and `rzg2l-csi2.c`. It also integrates with device tree compatibles `renesas,rzg2l-cru` and `renesas,r9a09g047-cru`, assigning different register maps and handlers for RZ/G2L and RZ/G3E-style hardware.

## Risks

Media graph setup assumes the current driver only supports CSI-2 as the upstream source. Errors after subdevice registration can leave partially initialized graph state if unwind paths are incomplete. SoC register maps are table-driven, so an incorrect offset or function pointer in `struct rzg2l_cru_info` would misprogram hardware across all video paths.

## Test/Build Signals

Build signals are successful linkage of `rzg2l-cru.o` from core, IP, and video objects. Runtime signals include platform probe success, IRQ request success, async notifier completion, subdev node registration, immutable media links in `media-ctl -p`, and correct compatible-specific max dimensions and IRQ behavior.
