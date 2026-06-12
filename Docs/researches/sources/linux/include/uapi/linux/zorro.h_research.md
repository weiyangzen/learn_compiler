# Research: sources/linux/include/uapi/linux/zorro.h

## Purpose
Defines the Amiga Zorro bus UAPI helpers and ROM/configuration structures.

## Important APIs/data structures
Exports ID packing/extraction macros `ZORRO_MANUF`, `ZORRO_PROD`, `ZORRO_EPC`, `ZORRO_ID`, typedef `zorro_id`, includes product IDs, GVP flag definitions, and structures `Node`, `ExpansionRom`, and `ConfigDev`.

## Control flow
Zorro bus code reads expansion ROM/configuration records, decodes manufacturer/product/extended-product fields with macros, and exposes or matches devices using `zorro_id` values.

## Dependencies
Includes `linux/types.h` and `linux/zorro_ids.h`.

## Integration points
Used by m68k/Amiga Zorro drivers, bus matching code, and tools that inspect Zorro expansion devices.

## Risks
The structures mirror legacy firmware/bus layouts; padding or type changes can break probing. Product ID macros rely on manufacturer names defined in `zorro_ids.h`.

## Test/build signals
Signals include m68k builds, Zorro device table matching, expansion ROM parsing on Amiga hardware or emulation, and compile tests for drivers including this header.
