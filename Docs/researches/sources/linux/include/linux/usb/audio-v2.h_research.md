# Research: sources/linux/include/linux/usb/audio-v2.h

## Purpose
This header defines USB Audio Class 2.0 descriptor structures, control selectors, function categories, and helper decoders.

## Important APIs/Data Structures
Important types include UAC2 AC/AS headers, format type I, clock source/selector/multiplier, input/output terminals, feature/effect units, isochronous endpoint descriptors, connector control blocks, and interrupt data messages. `uac_v2v3_control_is_readable` and `uac_v2v3_control_is_writeable` decode two-bit control fields.

## Control Flow
The inline control helpers shift by `(control - 1) * 2` to inspect readability or writability bits. The rest of the file supplies packed descriptor layouts and constants for parser/control code.

## Dependencies
It depends on `linux/types.h` and shared UAC 1.0 definitions from `audio.h` by convention.

## Integration Points
USB audio host and gadget code use these definitions when parsing or emitting UAC2 descriptors and issuing class-specific controls.

## Risks
Variable-length descriptors require exact length calculations such as `UAC2_DT_FEATURE_UNIT_SIZE`. Control selector numbering is one-based for helper calls.

## Test/Build Signals
Signals include USB audio driver builds, descriptor parser tests with UAC2 devices, and control read/write behavior for clocks, terminals, and feature units.
