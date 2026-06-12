# Research: sources/linux/arch/sparc/prom/ranges.c

## Purpose
Translates PROM `ranges` properties for obio and generic child buses so register addresses are normalized into parent bus address spaces.

## Important APIs/Data Structures
- Internal translators: `prom_adjust_regs()` and `prom_adjust_ranges()`.
- Public entry points: `prom_apply_obio_ranges()`, `prom_ranges_init()`, and `prom_apply_generic_ranges()`.

## Control Flow
- `prom_ranges_init()` looks for the `obio` node and caches its `ranges` property if present.
- Range-application helpers then rewrite register space IDs and physical addresses by composing child-to-parent translations, optionally folding parent ranges into child ranges first.

## Dependencies
- Depends on PROM tree accessors and the `linux_prom_ranges` or `linux_prom_registers` layouts.

## Integration Points
- Supports bus-device discovery code that needs normalized register resources on SPARC32 platforms with nested PROM bus ranges.

## Risks
- Range composition logic is easy to get subtly wrong, especially when parent and child address windows partially overlap.
- The code logs mismatches but often proceeds, so a bad range can propagate into later device setup.

## Test/Build Signals
- Runtime signals include the optional `obio_ranges` banner and correct translated register resources for devices behind ranged buses.
