# Research: sources/linux/drivers/media/pci/cx25821/cx25821-biffuncs.h

## Purpose
Provides small inline bit manipulation helpers used by cx25821 Medusa video programming.

## Important APIs/data structures
- `SetBit(Bit)` returns `1 << Bit`.
- `getBit(u32 sample, u8 index)` returns one selected bit as `u8`.
- `clearBitAtPos(u32 value, u8 bit)` clears a bit.
- `setBitAtPos(u32 sample, u8 bit)` sets a bit.

## Control flow
All behavior is inline expression-level control with no branching except the arithmetic operations implied by shifts and masks.

## Dependencies
Requires kernel integer types `u8` and `u32`. No hardware access is performed in this header.

## Integration points
`cx25821-medusa-video.c` uses the set/clear helpers when updating decoder timing, video-standard, and DENC control registers after reading current values over I2C.

## Risks
Shifts are performed with `1` as an `int`, so callers should keep bit numbers in a range that is valid for a 32-bit mask. There is no range checking, and `SetBit` uses upper camel-case inconsistent with the inline helper names.

## Test/build signals
Build validates inlining and type visibility. Runtime signals are indirect: correct register bit updates in Medusa initialization and procamp control paths.
