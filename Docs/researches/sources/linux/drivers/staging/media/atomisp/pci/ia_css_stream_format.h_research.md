# Research: sources/linux/drivers/staging/media/atomisp/pci/ia_css_stream_format.h

## Purpose
This header declares input-format utility support for CSS stream sizing.

## Important APIs/Data Structures
The API is `ia_css_util_input_format_bpp(enum atomisp_input_format format, bool two_ppc)`, returning bits per pixel for a platform input format and pixel-per-clock mode.

## Control Flow
No local implementation exists. Callers ask for format BPP during stream, MIPI, and buffer-size calculations.

## Dependencies
It includes `type_support.h` and the AtomISP platform format enum from `../../../include/linux/atomisp_platform.h`.

## Integration Points
MIPI size calculation, stream input configuration, and input formatter setup use this mapping to compute line sizes and memory needs.

## Risks
The include guard closing comment names `__ATOMISP_INPUT_FORMAT_H`, which differs from the actual guard and may confuse maintenance. Incorrect BPP mapping causes buffer-size and packetization errors.

## Test/Build Signals
Build validates the platform format enum. Runtime signals include correct sizing for RAW, YUV, RGB, and embedded formats across one- and two-pixels-per-clock modes.
