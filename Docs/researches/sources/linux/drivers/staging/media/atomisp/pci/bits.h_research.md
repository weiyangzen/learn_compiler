# Research: sources/linux/drivers/staging/media/atomisp/pci/bits.h

## Purpose
Provides HRT bit-mask and bitfield manipulation macros for generated hardware register code.

## Important APIs/Data Structures
Defines `_hrt_ones_*` constants for 0-32 one-bit masks and macros `_hrt_mask()`, `_hrt_get_bits()`, `_hrt_set_bits()`, `_hrt_get_bit()`, `_hrt_set_bit()`, `_hrt_set_lower_half()`, and `_hrt_set_upper_half()`.

## Control Flow
No runtime control flow beyond macro expansion. Set macros modify the passed word expression through masking and shifting.

## Dependencies
Depends on `<linux/args.h>` for `CONCATENATE()`.

## Integration Points
Used by hardware register definitions and private accessors that need consistent field extraction/packing.

## Risks
Macros can evaluate arguments in assignment contexts and require valid bit widths. Widths beyond the enumerated `_hrt_ones_*` range fail at compile time or expand incorrectly.

## Test/Build Signals
Compilation of register users validates macro names. Bitfield unit tests or register dump comparisons should verify field packing for boundary widths.
