# Research: sources/linux/lib/packing.c

## Purpose
`packing.c` converts integer and structure field values between CPU-native layout and packed bitfield buffers with hardware-specific byte/word/bit ordering quirks.

## Important APIs/Data Structures
- `pack()` and `unpack()` are the preferred u64 bitfield conversion APIs.
- `packing()` is the deprecated combined operation wrapper.
- `pack_fields_u8()`, `pack_fields_u16()`, `unpack_fields_u8()`, and `unpack_fields_u16()` implement field-array helpers used by public macros.
- Quirk flags include `QUIRK_LSW32_IS_FIRST`, `QUIRK_LITTLE_ENDIAN`, and `QUIRK_MSB_ON_THE_RIGHT`.

## Control Flow
`calculate_box_addr()` maps logical byte positions to physical buffer offsets according to word and byte-order quirks. Packing and unpacking iterate logical bytes covering the requested bit range, compute masks and projections between packed bytes and the u64 value, optionally bit-reverse byte order, and update either the buffer or output value. Field helpers read or write structure fields by offset and size, then call the scalar pack/unpack routines.

## Dependencies
The file depends on `linux/packing.h` for field descriptors and quirks, bit mask helpers, bit reversal, errno, and export/module infrastructure.

## Integration Points
Drivers for devices with unusual register or descriptor layouts use these helpers to avoid open-coded bit manipulation. `packing_test.c` provides direct KUnit coverage for scalar and field-array behavior.

## Risks
`__pack()` warns but still truncates values that do not fit. Field helpers trust descriptors not to overlap and trust field sizes to match the pointed structure. Invalid `startbit`, `endbit`, or buffer length are rejected only by public scalar wrappers; internal helpers assume validated arguments.

## Test/Build Signals
KUnit coverage in `packing_test.c` exercises aligned, unaligned, all-ones, varying buffer lengths, all quirk combinations, and field packing/unpacking. Build should also check exported symbols and macro compatibility for packed field descriptors.

