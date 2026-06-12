# Research: sources/linux/drivers/video/fbdev/edid.h

## Purpose
This header defines legacy EDID/DDC byte offsets and extraction macros used by fbdev code to parse base EDID blocks and detailed timing descriptors.

## Important APIs/Data Structures
The file provides constants for EDID block size, header offsets, manufacturer/model/serial fields, timing descriptor locations, DPMS flags, standard timing descriptors, and detailed timing descriptor fields. Macros such as `UPPER_NIBBLE`, `LOWER_NIBBLE`, `COMBINE_HI_8LO`, `PIXEL_CLOCK`, `H_ACTIVE`, `V_ACTIVE`, sync widths, and size fields expect a local pointer named `block`.

## Control Flow
There is no executable control flow. Consumers include the header and evaluate macros while parsing EDID bytes, especially detailed timing blocks.

## Dependencies
The header depends only on C preprocessing and an including parser that supplies a `block` byte pointer. It is included by `fsl-diu-fb.c` for the `EDID_LENGTH` constant and is compatible with fbdev EDID parsing helpers.

## Integration Points
Framebuffer drivers use these definitions when accepting EDID data from firmware, DDC, or device tree and converting it into fbdev monitor specifications or mode databases.

## Risks
Many macros reference `block` implicitly, which is fragile and easy to misuse outside the original parsing style. The definitions cover base EDID fields only and do not validate checksum or extension blocks.

## Test/Build Signals
Build signals are successful inclusion by fbdev drivers without symbol conflicts. Runtime signals are indirect: EDID buffers of exactly `EDID_LENGTH` are accepted by drivers such as the Freescale DIU driver and parsed by fbdev monitor-spec helpers.
