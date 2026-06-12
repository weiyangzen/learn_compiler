# Research: sources/linux/drivers/media/platform/renesas/vsp1/vsp1_hsit.c

## Purpose
This file implements the VSP1 HSI/HST hue-saturation transform entities. It models both forward RGB-to-HSV conversion and inverse HSV-to-RGB conversion through one implementation parameterized by the `inverse` flag.

## Important APIs/data structures
- `struct vsp1_hsit` embeds the common entity and an `inverse` boolean.
- `hsit_codes[]` lists ARGB8888 and AHSV8888 media-bus formats.
- `hsit_enum_mbus_code()`, `hsit_enum_frame_size()`, and `hsit_set_format()` expose direction-dependent sink/source formats.
- `hsit_configure_stream()` enables either `VI6_HSI_CTRL` or `VI6_HST_CTRL`.
- `vsp1_hsit_create()` creates an HSI or HST entity depending on the `inverse` argument.

## Control flow
Create assigns entity type/name based on direction, then initializes a two-pad subdevice. Format negotiation fixes the sink code to ARGB for forward HST and AHSV for inverse HSI, clamps dimensions, propagates dimensions to the source pad, and flips the source code to the converted format. Stream configuration writes the appropriate enable register.

## Dependencies
It depends on VSP1 device, display-list, entity, and HSIT headers plus V4L2 subdev helpers and media-bus formats.

## Integration points
`vsp1_drv.c` creates both HSI and HST when `VSP1_HAS_HSIT` is present. Pipelines use the entity to convert color representation before/after CLU/HGT-style HSV processing.

## Risks
Direction is easy to confuse: `inverse` selects HSI register enable and AHSV sink to ARGB source. The code uses bitwise `|` in boolean pad/direction tests; it works with boolean operands but is less idiomatic than `||`. The subdev ops omit the shared core ops, so event/control behavior differs from entities that install `vsp1_entity_core_ops`.

## Test/build signals
Build signals include HSI/HST register macros resolving. Runtime signals include correct ARGB/AHSV pad code enumeration, dimension propagation, and hardware enable bits in display lists when the entity is in a pipeline.
