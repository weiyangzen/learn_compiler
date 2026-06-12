# Research: sources/linux/drivers/staging/media/atomisp/pci/sh_css_stream_format.c

## Purpose
This file maps AtomISP input stream formats to the number of bits per subpixel used by CSS input and MIPI sizing code.

## Important APIs/Data Structures
`sh_css_stream_format_2_bits_per_subpixel(enum atomisp_input_format format)` is the sole API. It returns 4, 5, 6, 7, 8, 10, 12, 14, or 16 for known RGB, RAW, YUV, binary, and user-defined formats, and returns 0 for unsupported values.

## Control Flow
The function is a switch over `atomisp_input_format`. Similar bit-depth formats are grouped together, with a default fallback of zero.

## Dependencies
It depends on `sh_css_stream_format.h` and `ia_css_stream_format.h` for the input-format enumeration.

## Integration Points
CSS stream configuration and input-system code can use this helper when calculating bus packing, buffer sizing, or MIPI subpixel widths from public stream format values.

## Risks
Unknown formats silently map to 0, so callers must treat zero as invalid. Adding new `atomisp_input_format` values without updating this switch can produce broken size calculations.

## Test and Build Signals
Build signals are enum availability and prototype consistency. Runtime signals include correct frame sizing for each supported sensor input format and rejection or fallback behavior when the helper returns zero.
