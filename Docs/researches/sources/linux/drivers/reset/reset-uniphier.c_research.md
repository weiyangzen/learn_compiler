# Research: sources/linux/drivers/reset/reset-uniphier.c

## Purpose
Implements syscon-backed reset controllers for many Socionext UniPhier system, media I/O, peripheral, and analog reset blocks.

## Important APIs/Data Structures
`struct uniphier_reset_data` describes one reset ID, syscon register offset, bit, and optional active-low flag. Macro helpers create sentinel-terminated descriptor arrays. `struct uniphier_reset_priv` stores the reset controller, device, syscon regmap, and selected descriptor array.

## Control Flow
Probe gets match data, obtains the parent syscon regmap, counts the maximum reset ID to set `nr_resets`, and registers reset ops. Assert/deassert scan the descriptor array for the requested ID, compute the bit value with active-low adjustment, and write the bit through regmap. Status scans the same table and reads the bit with polarity correction.

## Dependencies
Depends on syscon/regmap, OF parent nodes, platform devices, reset-controller core, and the UniPhier reset ID conventions encoded in the descriptor tables.

## Integration Points
The OF table covers many `socionext,uniphier-*-reset`, `*-mio-reset`, `*-sd-reset`, `*-peri-reset`, and `*-adamv-reset` compatibles. Consumers use sparse numeric IDs; unsupported IDs return `-EINVAL`.

## Risks
Every operation linearly scans descriptor arrays, which is acceptable for these small tables but depends on correct sentinel placement. Sparse IDs make `nr_resets` larger than the number of valid descriptors, so consumers can request IDs that are in range but not handled.

## Test/Build Signals
Build should validate regmap and reset APIs. Runtime validation should cover active-low and active-high entries, parent syscon lookup, and unsupported-ID error paths.
