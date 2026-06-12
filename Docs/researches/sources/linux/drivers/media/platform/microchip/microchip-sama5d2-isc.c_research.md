# Research: sources/linux/drivers/media/platform/microchip/microchip-sama5d2-isc.c

## Purpose
This file is the SAMA5D2-specific Microchip ISC V4L2 capture driver. It supplies hardware limits, format tables, register offsets, clock requirements, and product callbacks for the shared ISC base.

## Important APIs/data structures
The driver defines SAMA5D2 output and input `isc_format` arrays, maximum dimensions of 2592x1944, a SAMA5D2 pipeline mask, gamma tables, and callbacks for CSC, CBC, color correction, DPC, gamma, RLP, control setup, and pipeline adaptation. Probe fills `struct isc_device` with these resources.

## Control flow
Probe allocates `isc_device`, maps registers through regmap, requests the shared ISC interrupt, initializes SoC callbacks/offsets/formats, initializes pipeline fields, gets/enables `hclock`, registers ISC clocks, registers the V4L2 device, parses endpoints, creates async notifiers, reads hardware version, initializes the media controller, enables runtime PM, enables ISPCK, and sets ISPCK rate at least as high as hclock. Remove unwinds PM, media, async subdevices, V4L2, clocks, and clock providers.

## Dependencies
The driver depends on OF graph endpoints, `hclock`, the internally registered ISPCK, regmap MMIO, runtime PM, V4L2 async subdevices, and the common ISC base/clock/scaler code.

## Integration points
The compatible string is `atmel,sama5d2-isc`. Endpoint parsing translates parallel/BT.656 bus flags into PFE polarity and CCIR bits. The common base uses this file's format tables and hooks during media validation and streaming.

## Risks
Probe error paths are complex because clocks, async notifiers, media entities, and PM are initialized in stages. SAMA5D2 lacks DPC support, so the callback intentionally does nothing. RLP mode remapping treats YCYC as YYCC for this hardware, which is a product-specific behavior that format changes must preserve.

## Test/build signals
Build requires `CONFIG_VIDEO_MICROCHIP_ISC`. Runtime signals include version logging, endpoint discovery, ISPCK enable/rate programming, media graph registration, supported format enumeration, and successful capture through SAMA5D2-specific offsets.
