# Research: sources/linux/drivers/media/platform/microchip/microchip-sama7g5-isc.c

## Purpose
This file is the SAMA7G5 eXtended ISC front end. It adapts the shared ISC base for XISC hardware with larger frame limits, different offsets, AXI burst sizing, optional MIPI input mode, and SAMA7G5-specific pipeline programming.

## Important APIs/data structures
It defines SAMA7G5 output/input `isc_format` arrays, maximum dimensions of 3264x2464, a pipeline mask, one gamma table, and callbacks for CSC, CBHS/CBC, color correction, DPC, gamma, RLP, controls, and pipeline adaptation. The probe routine populates `struct isc_device` with SAMA7G5 register offsets and format tables.

## Control flow
Probe maps registers, requests the common interrupt, fills SoC configuration, initializes pipeline regmap fields, enables `hclock`, registers ISC clocks, registers V4L2, parses OF endpoints with optional `microchip,mipi-mode`, registers async notifiers, reads version, initializes the media controller, and enables runtime PM. Unlike SAMA5D2, ISPCK is not required and the device is clocked by MCK/hclock paths.

## Dependencies
The driver depends on OF graph endpoints, `hclock`, regmap MMIO, runtime PM, V4L2 async infrastructure, and common ISC helpers. It matches `microchip,sama7g5-isc`.

## Integration points
This front end plugs XISC into the same common media/vb2/AWB path as SAMA5D2. Endpoint parsing sets PFE polarity, BT.656 flags, and MIPI mode. Product callbacks program DPC black offset, gamma bipartite mode, hue/saturation neutral values, and RLP YUV mode bits.

## Risks
The XISC input-format table exposes `V4L2_PIX_FMT_Y16` as an output but does not list a `Y16` input mbus code, so grey/raw conversion paths must be validated carefully. MIPI mode comes from a device-tree boolean rather than endpoint bus type alone. Error unwinding must handle common clock cleanup even though ISPCK is absent.

## Test/build signals
Build requires `CONFIG_VIDEO_MICROCHIP_XISC`. Runtime signals include version logging, MIPI/parallel endpoint parsing, media graph registration, XISC scaler links, supported YUV/UYVY/VYUY output formats, and streaming with SAMA7G5 offset programming.
