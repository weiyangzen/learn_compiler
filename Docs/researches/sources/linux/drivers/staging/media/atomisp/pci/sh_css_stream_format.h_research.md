# Research: sources/linux/drivers/staging/media/atomisp/pci/sh_css_stream_format.h

## Purpose
This header declares the stream-format bit-depth helper used by AtomISP CSS stream configuration.

## Important APIs/Data Structures
The single API is `sh_css_stream_format_2_bits_per_subpixel(enum atomisp_input_format format)`, which converts an AtomISP input format enum into a subpixel bit count.

## Control Flow
There is no executable flow. Including code calls the helper when it needs format-derived packing or sizing data.

## Dependencies
The header includes `ia_css_stream_format.h` so callers have the `enum atomisp_input_format` declaration.

## Integration Points
It connects stream format definitions to implementation in `sh_css_stream_format.c`, and can be included by input-system, MIPI, or stream-validation code.

## Risks
The helper's return contract is not documented in the header beyond the type; callers must know that zero means unknown/unsupported.

## Test and Build Signals
Build signals are successful inclusion wherever stream formats are converted. Runtime signals include expected bit-depth decisions for RAW/YUV/RGB and user-defined stream formats.
