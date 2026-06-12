# Research: sources/linux/drivers/clk/davinci/psc.h

## Purpose
This header defines the descriptor format, helper macros, quirk flags, and init-data ABI for DaVinci PSC clock providers.

## Important APIs/Data Structures
- `LPSC_*` flags describe module behavior such as always-enabled, parent-rate propagation, forced transitions, and local reset support.
- `struct davinci_lpsc_clkdev_info` stores `(con_id, dev_id)` alias pairs.
- `LPSC_CLKDEV1/2/3` macros build static alias arrays, and `LPSC(...)` builds `struct davinci_lpsc_clk_info` entries.
- `struct davinci_psc_init_data` packages parent bulk clocks and an init callback for the generic PSC platform driver.

## Control Flow
- No runtime logic lives here; the macros and structures are consumed by `psc-da850.c` and interpreted by `psc.c`.
- The generic driver uses `davinci_psc_init_data` to acquire parents before calling a SoC-specific registration function.

## Dependencies
- Depends on common clock type definitions and standard integer types.
- Shared by both generic PSC logic and platform-specific description sources.

## Integration Points
- Provides the compile-time contract that links per-SoC PSC tables to the generic registration engine.
- Exposes external init-data symbols for DA850 platform-driver matching.

## Risks
- Macro-generated parent names are string-based, so mistakes in source tables become runtime lookup failures rather than type-checked errors.
- Flag semantics are subtle; a wrong `LPSC_FORCE` or `LPSC_LOCAL_RESET` bit changes hardware sequencing materially.

## Test/Build Signals
- Header-only validation is indirect through successful compilation and correct runtime interpretation by `psc.c`.
- Alias-table and init-data mismatches typically surface during probe or consumer clock lookup.
