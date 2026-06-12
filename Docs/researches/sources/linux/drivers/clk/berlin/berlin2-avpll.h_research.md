# Research: sources/linux/drivers/clk/berlin/berlin2-avpll.h

## Purpose
Declares the public quirk flags and registration functions for Berlin2 AVPLL clocks.

## Important APIs/Data Structures
- Quirk bits: `BERLIN2_AVPLL_BIT_QUIRK` and `BERLIN2_AVPLL_SCRAMBLE_QUIRK`.
- `berlin2_avpll_vco_register()`
- `berlin2_avpll_channel_register()`

## Control Flow
This header contributes no runtime logic. Consumers pass a mapped base, names, parent name, quirk flags, and CCF flags into the declared registration helpers.

## Dependencies
- Implicitly depends on Linux bit macros for `BIT()`.
- Consumed by `berlin2-avpll.c` and top-level SoC setup files such as `bg2.c`.

## Integration Points
- Encodes the minimal API needed for Berlin SoC registration code to instantiate AVPLL VCO and channel clocks.
- The quirk flags are the only formal way for top-level code to request shifted bit handling or scrambled channel numbering.

## Risks
- Small surface area means all variant support is compressed into two flags; any future AVPLL incompatibility likely requires API expansion.
- The registration API does not advertise cleanup ownership, which matters because the implementation allocates persistent objects.

## Test/Build Signals
- Build signal is successful inclusion and linkage against the exported functions.
- No direct tests or assertions appear here.
