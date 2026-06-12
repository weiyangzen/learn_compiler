# Research: sources/linux/drivers/net/wireless/broadcom/b43legacy/ilt.h

## Purpose
`ilt.h` declares b43legacy internal lookup table sizes, exported calibration table symbols, and ILT access helper prototypes.

## Important APIs and Data Structures
- Size macros define expected lengths for rotor, retard, fine-frequency, noise, noise-scale, and sigma-square tables.
- `extern const` declarations expose the table arrays implemented in `ilt.c`.
- Public helpers are `b43legacy_ilt_write()`, `b43legacy_ilt_write32()`, and `b43legacy_ilt_read()`.

## Control Flow
This header has no runtime control flow. It establishes compile-time table contracts and allows PHY code to call the ILT register helpers.

## Dependencies
The helper prototypes depend on `struct b43legacy_wldev`, normally available from `b43legacy.h` before including this header in users. The table types use fixed-width integer aliases from kernel headers included earlier in the include chain.

## Integration Points
`ilt.c` implements the symbols. PHY/radio initialization code uses the table declarations and helper prototypes to program internal hardware tables.

## Risks
Changing size macros without changing array definitions and all consumers can break loops or cause out-of-bounds access. Because the tables are external data rather than encapsulated objects, consumers must use the correct size macro for each array.

## Test/Build Signals
Compilation should catch missing table symbols or type mismatches. Runtime validation is indirect through successful PHY initialization and expected radio calibration behavior.
