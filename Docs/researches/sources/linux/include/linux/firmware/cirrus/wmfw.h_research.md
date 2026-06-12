# Research: sources/linux/include/linux/firmware/cirrus/wmfw.h

## Purpose
This header defines the on-disk/in-memory layout constants and structures for Cirrus/WMFW DSP firmware and coefficient files.

## Important APIs/Data Structures
It defines maximum name lengths, coefficient flags/types, DSP core identifiers, region types, coefficient block types, and packed structures such as `wmfw_header`, `wmfw_footer`, ADSP size headers, `wmfw_region`, ID headers, algorithm headers, coefficient data headers, and `wmfw_coeff_item`.

## Control Flow
The header has no executable code. Firmware parsers consume these packed layouts to walk wmfw/bin files and build DSP regions, controls, and algorithm metadata.

## Dependencies
It includes `linux/types.h` for fixed-width integer types.

## Integration Points
`cs_dsp` firmware loading, Cirrus DSP tests, and firmware blob generation/parsing depend on these exact layouts.

## Risks
Structures describe binary firmware ABI. Packing, endianness, length fields, and version-specific headers must match firmware producer output exactly.

## Test/Build Signals
Build signals are cs_dsp parser and test utility compilation. Runtime signals include loading known-good wmfw/bin files, rejecting malformed blocks, and KUnit parser coverage.
