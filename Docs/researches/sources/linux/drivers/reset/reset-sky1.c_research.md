# Research: sources/linux/drivers/reset/reset-sky1.c

## Purpose
Provides reset control for CIX Sky1 system-control and S5 system-control regmap blocks. It maps many SoC reset IDs to register offsets and active-low reset bits.

## Important APIs/Data Structures
`struct sky1_src_signal` records offset and bit mask. `struct sky1_src_variant` selects a signal table and count. `struct sky1_src` stores the reset controller, signal table, and syscon regmap.

## Control Flow
Probe allocates state, obtains match data, converts the device node to a regmap, installs the selected signal table, and registers reset ops. Assert writes zero to the target bit, deassert writes the bit, both followed by a 50-100 us sleep. Reset performs assert then deassert. Status reads the register and reports asserted when the bit is clear.

## Dependencies
Depends on syscon regmap lookup, OF platform matching, reset-controller core, delays, and CIX Sky1 reset binding headers.

## Integration Points
Compatible strings select either the FCH signal table (`cix,sky1-system-control`) or the larger S5 table (`cix,sky1-s5-system-control`). Consumers use reset IDs from the included DT bindings.

## Risks
`sky1_reset_assert()` and deassert ignore `sky1_reset_set()` return values, so regmap write failures are not propagated. Sparse or wrong binding IDs can index invalid table entries.

## Test/Build Signals
Build coverage requires both CIX binding headers. Runtime validation should confirm regmap lookup, controller registration, and active-low status behavior across representative reset groups.
