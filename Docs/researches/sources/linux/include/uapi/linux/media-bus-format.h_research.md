# Research: sources/linux/include/uapi/linux/media-bus-format.h

## Purpose
This header defines numeric media bus format codes used by V4L2/media subdevices to describe pixel, compressed, fixed, and metadata formats on hardware data buses.

## Important APIs/data structures
- `MEDIA_BUS_FMT_FIXED` and `MEDIA_BUS_FMT_METADATA_FIXED` cover non-configurable formats.
- RGB, YUV/greyscale, Bayer, JPEG, vendor-specific, HSV, and generic metadata format macros assign stable hexadecimal format codes.
- Naming encodes component order, bit depth, transfer grouping (`1X`, `2X`, `3X`), endian/sample order, padding position, and panel standards such as SPWG/JEIDA.

## Control flow
Media subdevice drivers and userspace negotiate pad formats by exchanging these codes through V4L2 subdev/media APIs. The selected code determines how samples are interpreted on the physical or logical bus.

## Dependencies
The header is standalone; consumers usually include it through V4L2/media headers.

## Integration points
It integrates with camera sensors, bridges, display panels, ISP pipelines, V4L2 subdev pad format negotiation, and media controller topology setup.

## Risks
Format numeric values are ABI and cannot change when new formats are inserted; the header tracks next free values by category. Names must precisely match layout semantics, or drivers may silently misinterpret pixel ordering. Consumers should not sort by numeric value for semantic grouping beyond documented categories.

## Test/build signals
Signals include V4L2 subdev format enumeration tests, media pipeline negotiation tests, compile checks in drivers, and golden mappings between bus codes and expected pixel packing.
