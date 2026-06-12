# Research: sources/linux/drivers/media/platform/sunxi/sun6i-csi/sun6i_csi.h

## Purpose
This header defines shared sun6i CSI driver state, port numbering, buffer wrapper state, and the ISP completion entry point.

## Important APIs/Data Structures
Important structures include `struct sun6i_csi_buffer`, `struct sun6i_csi_v4l2`, `struct sun6i_csi_device`, and `struct sun6i_csi_variant`. Port constants identify parallel, MIPI CSI-2, and ISP graph ports.

## Control Flow
The header establishes cross-file control flow: core probe owns `sun6i_csi_device`, bridge setup fills bridge state, capture setup fills capture state, and IRQ dispatch calls capture helpers through the shared device pointer.

## Dependencies
It includes V4L2 device and vb2 V4L2 headers plus the bridge and capture headers. The device structure embeds regmap, clock, reset, and media/V4L2 state used across implementation files.

## Integration Points
`sun6i_csi_isp_complete` is the key integration hook for ISP-driven graph ownership. It allows a remote ISP-linked subdevice to supply `v4l2_dev` and `media_dev` before capture registration.

## Risks
Because `sun6i_csi_device` centralizes all state, lifetime ordering across bridge, capture, V4L2 roots, and runtime resources matters. The `isp_available` flag changes registration ownership and cleanup paths.

## Test/Build Signals
Compilation validates structure/prototype consistency. Runtime validation comes from both topologies: standalone CSI capture and CSI connected through an ISP media graph.
