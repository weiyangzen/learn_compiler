# Research: sources/linux/include/soc/imx/revision.h

## Purpose
Defines i.MX silicon revision constants and declares helper functions for querying and printing SoC revision information.

## Important APIs/Data Structures
Macros encode revisions 1.0 through 3.3 and `IMX_CHIP_REVISION_UNKNOWN`. Functions include per-family revision queries for MX25, MX27, MX31, MX35, MX51, and MX53, generic `imx_get_soc_revision()`, and `imx_print_silicon_rev()`.

## Control Flow
Platform detection code reads silicon revision through the family-specific or generic helper, compares it with revision constants, and optionally prints the CPU/revision string during boot.

## Dependencies
No explicit includes. Implementations are elsewhere in i.MX platform code.

## Integration Points
Used by i.MX machine and driver code to apply silicon errata, feature gates, or logging based on chip revision rather than CPU type alone.

## Risks
Revision constants are not CPU IDs; mixing them with `cpu.h` values would produce wrong gates. Older family-specific helpers may be unavailable or meaningless on newer i.MX SoCs. Unknown revision must be handled conservatively.

## Test/Build Signals
Build signals include i.MX platform users linking to revision helpers. Runtime signals include correct boot log revision output, generic revision matching family-specific values, and errata paths activating only on intended revisions.
