# Research: sources/linux/drivers/staging/media/deprecated/atmel/atmel-sama7g5-isc.c

## Purpose
`atmel-sama7g5-isc.c` is the deprecated platform driver for the SAMA7G5 Microchip XISC camera controller. It provides SAMA7G5-specific format tables, pipeline hooks, gamma configuration, MIPI-aware endpoint parsing, probe/remove, and runtime PM using the shared ISC base.

## Important APIs/data structures
- `sama7g5_controller_formats` includes additional output formats such as UYVY, VYUY, and Y16 compared with SAMA5D2.
- `sama7g5_formats_list` maps sensor input mbus codes and PFE bus settings.
- Product hooks configure CSC, CBHS/CBC, color correction, DPC, gamma bipartite mode, RLP, contrast control defaults, and pipeline masking.
- `isc_sama7g5_gamma_table` supplies the SAMA7G5 bipartite gamma table.
- `microchip_xisc_probe()` and `microchip_xisc_remove()` implement platform lifecycle.

## Control flow
Probe allocates state, maps registers, initializes regmap, requests the common ISC interrupt, fills hooks/offsets/format tables/max dimensions/DMA burst settings, marks ISPCK as not required, initializes pipeline fields, enables hclock, initializes ISC clocks, registers the V4L2 device, parses endpoints, registers async notifiers, enables runtime PM, and logs the XISC version. Endpoint parsing records parallel polarity/BT.656 flags and also sets `ISC_PFE_CFG0_MIPI` when the `microchip,mipi-mode` property is present. Remove disables PM, cleans subdev notifiers, unregisters V4L2, disables hclock, and unregisters clocks.

## Dependencies
The file depends on common ISC base/clock exports, SAMA7G5 register offsets, OF graph/fwnode, regmap MMIO, V4L2 subdev APIs, common clock, PM runtime, and compatible string `microchip,sama7g5-isc`.

## Integration points
It adapts the generic ISC V4L2/vb2 engine to SAMA7G5 hardware by installing product hooks and offsets into `struct isc_device`. It binds sensors through V4L2 async notifiers and relies on the common base for video-node and streaming behavior.

## Risks
MIPI mode is a top-level device-tree boolean that affects every endpoint; mixed endpoint types would need care. ISPCK is not registered for SAMA7G5, so shared clock changes must preserve optional ISPCK behavior. Product-specific DPC/gamma/RLP programming differs from SAMA5D2 and can alter image output if masks are wrong. The driver is deprecated.

## Test/build signals
Build with `CONFIG_VIDEO_ATMEL_XISC`. Runtime signals include successful probe on `microchip,sama7g5-isc`, XISC version log, sensor async bind, video node creation, format enumeration including SAMA7G5-specific formats, and streaming through the common DMA interrupt path.
