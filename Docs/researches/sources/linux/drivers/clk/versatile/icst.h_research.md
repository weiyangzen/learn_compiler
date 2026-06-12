# Research: sources/linux/drivers/clk/versatile/icst.h

## Purpose
This header defines the parameter and VCO data structures plus frequency bounds used by the generic ICST math helper layer.

## Important APIs/Data Structures
- `struct icst_params` contains the reference rate, legal VCO/range bounds, and chip-specific divider tables.
- `struct icst_vco` holds the encoded `v`, `r`, and `s` values.
- Declares `icst_hz()` and `icst_hz_to_vco()`.
- Provides ICST307 and ICST525 frequency limit constants and exports the chip-specific table symbols.

## Control Flow
- Callers fill an `icst_params` instance, then use the helper functions to convert between frequency requests and register fields.

## Dependencies
- Pure header for the local ICST helper stack.

## Integration Points
- Included by both `icst.c` and board-facing wrappers such as `clk-icst.c`, `clk-versatile.c`, and `clk-impd1.c`.

## Risks
- Incorrect parameter tables lead directly to wrong divider selection.
- The comments encode important electrical assumptions; mismatched hardware revisions would require new parameter sets.

## Test/Build Signals
- No direct tests or build directives.
- Correctness is validated through consumers that rely on its frequency math.
