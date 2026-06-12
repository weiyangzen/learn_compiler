# Research: sources/linux/include/linux/hil.h

## Purpose
This header defines HP Human Interface Loop protocol timing, packet bit layout, command opcodes, error/control bits, and device identification constants.

## Important APIs/Data Structures
The key type is `hil_packet` (`u32`). The header defines wire and packet bit positions, HIL error/control bits, command enum values, timing constants, and many IDD/descriptor masks for keyboard, pointer, tablet, touchscreen, barcode, and miscellaneous device classes.

## Control Flow
Controller code builds packets by combining address, command, data, and control/error bits. Device discovery and input decoding use IDD records and command responses to classify devices and interpret loop events.

## Dependencies
It includes `asm/types.h` for fixed-width integer types.

## Integration Points
`hil_mlc.h`, HP SDC-backed MLC drivers, and serio/input drivers use this protocol vocabulary for legacy HP input devices.

## Risks
Bit positions are protocol-defined; changes or wrong masks corrupt command transmission and device classification. Timing constants are hardware-sensitive and can cause missed responses if shortened.

## Test/Build Signals
Build HP HIL and MLC drivers on supported architectures. Runtime validation requires loop discovery, self-test, poll/re-poll, IDD/EXD/RNM response parsing, and error-bit handling.
