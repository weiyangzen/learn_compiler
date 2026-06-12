# Research: sources/linux/include/linux/usb/audio-v3.h

## Purpose
This header defines USB Audio Class 3.0 descriptor layouts, constants, BADD profile values, and high-capability descriptor metadata.

## Important APIs/Data Structures
Key structures include high-capability descriptor headers, cluster descriptors and segments, AC headers, terminals, feature units, clock descriptors, power domains, AS headers, isochronous endpoint descriptors, insertion control blocks, and interrupt messages. Macros cover UAC3 descriptor types, segment/channel metadata, control selectors, BADD entity IDs, endpoint packet sizes, sample rate, and power-domain recovery times.

## Control Flow
There is no executable logic. The file maps specification-defined packed binary layouts into C structures and constants.

## Dependencies
It depends on `linux/types.h` and shares concepts with `audio.h` and `audio-v2.h`.

## Integration Points
USB audio parsers and gadget functions use it to understand UAC3 and BADD descriptors while reusing common UAC definitions.

## Risks
The header contains variable-length descriptors and repeated macro names, so include context and parser length checks matter. Packed little-endian fields must be converted before arithmetic.

## Test/Build Signals
Signals include UAC3-capable audio driver builds, descriptor parsing with BADD devices, and validation of power-domain and cluster metadata.
