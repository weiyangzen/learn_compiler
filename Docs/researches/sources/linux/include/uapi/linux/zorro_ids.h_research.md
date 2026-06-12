# Research: sources/linux/include/uapi/linux/zorro_ids.h

## Purpose
Provides the registry of Amiga Zorro manufacturer and product identifiers used with `ZORRO_ID()`.

## Important APIs/data structures
The file is a long list of `ZORRO_MANUF_*` numeric IDs and `ZORRO_PROD_*` composed IDs for boards, RAM expansions, SCSI/IDE controllers, graphics cards, network cards, and other Zorro peripherals.

## Control flow
There is no executable flow. Drivers and bus matching tables compare discovered expansion ROM IDs against these constants to identify hardware.

## Dependencies
It expects `ZORRO_ID()` to be defined by `zorro.h` when composing product constants.

## Integration points
Included by `zorro.h` and used by Zorro bus drivers and device ID tables throughout Amiga/m68k support.

## Risks
Duplicate or historically ambiguous IDs exist in old hardware ecosystems, so renaming or changing values would break matching. New constants must avoid collisions and preserve established aliases.

## Test/build signals
Signals include compile coverage of Zorro drivers, hardware/emulator device matching, and table lookups for known expansion boards.
