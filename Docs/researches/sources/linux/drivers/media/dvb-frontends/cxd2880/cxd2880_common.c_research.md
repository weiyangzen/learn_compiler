# Research: sources/linux/drivers/media/dvb-frontends/cxd2880/cxd2880_common.c

## Purpose
Implements the shared signed-value conversion helper used by CXD2880 monitor paths when hardware exposes two's-complement values in fields narrower than 32 bits.

## Important APIs/Data Structures
`cxd2880_convert2s_complement(u32 value, u32 bitlen)` returns a signed `int`. It uses `GENMASK()` to sign-extend when the field sign bit is set, or mask to the field width otherwise.

## Control Flow
The function accepts a raw register value and bit length. If `bitlen` is zero or at least 32, it returns the value cast to `int`. Otherwise it tests bit `bitlen - 1`, sign-extends negative values, and masks positive values.

## Dependencies
Includes `cxd2880_common.h`, which brings in Linux type and bit helper definitions.

## Integration Points
Carrier offset, RF level, and other monitor calculations call this helper before scaling raw register values into Hz, ppm, dB, or dBm-derived units.

## Risks
Callers must pass a field width matching the hardware register definition. A wrong `bitlen` changes sign interpretation and can invert or corrupt measurement output.

## Test/Build Signals
Compilation validates the helper declaration. Unit-style checks should cover sign extension at representative widths such as 11, 28, and 29 bits, plus boundary handling for 0 and 32.
