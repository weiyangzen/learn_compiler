# Research: sources/linux/arch/arm/mach-omap2/id.h

## Purpose
Defines the minimal shared data structure for representing an OMAP die identifier split across four 32-bit registers.

## Important APIs/Data Structures
- `struct omap_die_id` with fields `id_0` through `id_3`.

## Control Flow
Header only. It contributes type information to runtime code in `id.c` and any caller that needs a packaged die-ID record.

## Dependencies
- Assumes kernel integer types such as `u32` are already visible through including context.

## Integration Points
- `id.c` fills this structure from TAP registers in `omap_get_die_id()`.
- Consumers can pass the structure to entropy collection or higher-level identification logic without exposing TAP register layout details.

## Risks
- The header does not include `<linux/types.h>`, so correctness depends on include order in consumers.
- The structure is purely positional; any SoC generation that changes register count or semantics would require coordinated updates in both this header and `id.c`.

## Test/Build Signals
- Very small, header-only contract with no standalone tests.
- Build health is implied by successful compilation of `id.c` and any other file using `struct omap_die_id`.
