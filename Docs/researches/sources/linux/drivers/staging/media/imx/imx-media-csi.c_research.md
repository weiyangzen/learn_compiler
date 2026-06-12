# Research: sources/linux/drivers/staging/media/imx/imx-media-csi.c

## Purpose

`imx-media-csi.c` implements the i.MX IPUv3 CSI subdevice. It receives data from a parallel/BT.656 source, CSI mux, or MIPI CSI-2 receiver and routes it either directly to downstream IPU blocks or through SMFC/IDMAC into the capture video node.

## Important APIs and Data Structures

`struct csi_priv` owns the subdevice, three pads, async notifier, capture video device, optional frame interval monitor, IPU CSI/SMFC/IDMAC resources, active formats, crop and compose rectangles, frame intervals, skip pattern, active vb2 buffers, underrun DMA buffer, IRQ state, destination routing, and stream count.

Key internal APIs include `csi_get_upstream_mbus_config()`, `csi_idmac_get_ipu_resources()`, `csi_idmac_start()/stop()`, `csi_setup()`, `csi_start()/stop()`, `csi_try_fmt()`, `csi_set_selection()`, `csi_link_setup()`, and the EOF/NFB4EOF interrupt handlers. The subdevice exports V4L2 core, video, pad, and internal operations through `csi_subdev_ops` and `csi_internal_ops`.

## Control Flow

Probe allocates `csi_priv`, sets DMA mask, reads IPU platform data, computes CSI/SMFC IDs, initializes timers, locks, the V4L2 subdevice, pads, control handler, optional pinctrl, and async notifier. Registration obtains the IPU CSI block, initializes default formats and frame intervals on all pads, creates the FIM instance, creates and registers the legacy capture video node on the IDMAC source pad, and leaves links to be managed by the media graph.

Link setup records one upstream source on the sink pad and one downstream sink on a source pad. The selected source pad determines whether the CSI destination is IDMAC, VDIC, or IC PRP. Enabling the IDMAC path adds FIM controls to the CSI control handler.

Format negotiation constrains sink dimensions, handles passthrough for raw Bayer and bus modes the IPU cannot process natively, propagates source-pad formats from crop/compose, and applies colorimetry rules. Selection controls crop and 1:1 or 1:2 downscaling through compose. Frame interval handling uses `csi_skip[]` to approximate requested IDMAC output rates by SMFC frame skipping.

Streaming validates that a source and sink are linked, gets upstream bus configuration, selects the CSI input mux, starts the upstream subdevice, delays for initial BT.656 frames, starts IDMAC resources if needed, programs the CSI window/downsize/interface/destination, starts FIM for IDMAC, and enables CSI. Stop waits for the final EOF before disabling CSI on IDMAC paths, then stops upstream, IDMAC, and FIM.

## Dependencies

The driver depends on V4L2 subdev/media-controller APIs, V4L2 async notifiers, videobuf2 DMA-contiguous helpers through capture integration, IPUv3 CSI/SMFC/IDMAC APIs, `media/imx.h` group IDs and controls, and local helpers from `imx-media.h`.

## Integration Points

This is the core capture-producing subdevice for `imx-media-capture.c`. It is registered as an async subdevice and triggers IPU internal subdevice registration when bound by the top-level media driver. It can feed VDIC and IC PRP through direct pads, feed a video node through IDMAC, receive from the MIPI CSI-2 bridge or muxes, and send FIM events that common device notification code forwards to reachable video nodes.

## Risks

CSI streaming has tight hardware ordering requirements. Disabling IDMAC before CSI is explicitly called out as a hang risk, so stop ordering must be preserved. Passthrough decisions depend on upstream bus config and pixel format metadata; bad metadata can program incompatible IPU paths. The driver maintains double-buffer state in IRQ context and uses an underrun buffer when no vb2 buffer is queued, so buffer lifetime and DMA allocation failures are important. Frame skipping modifies intervals by fixed ratios only, not arbitrary rates.

The inspected source chunk shows a truncated or malformed `csi_idmac_eof_timeout()` region in this subset output; if the underlying file has the same structure, build failure is likely. Duplicate or misplaced declarations should be checked by compiling this exact tree.

## Test and Build Signals

Build signals include successful compilation with the IPUv3 CSI platform driver and no syntax errors around timeout/IDMAC functions. Runtime signals include async binding, media graph links, CSI source mux selection, capture node registration, direct CSI-to-VDIC/IC routing, IDMAC capture with EOF interrupts, NFB4EOF error marking, EOF timeout queue error handling, crop/compose negotiation, and FIM event subscription.
