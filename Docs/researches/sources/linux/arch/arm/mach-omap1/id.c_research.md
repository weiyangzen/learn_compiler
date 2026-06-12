# Research: sources/linux/arch/arm/mach-omap1/id.c

## Purpose
OMAP1 CPU identification logic. It reads JTAG, DIE revision, and OMAP ID registers, matches them against a known table, publishes the resulting revision value, and fills the system serial numbers.

## Important APIs/Data Structures
- `struct omap_id omap_ids[]`: match table keyed by JTAG ID, die revision, and OMAP ID.
- `omap_rev()`: exported getter for the computed revision word.
- Helper probes `omap_get_jtag_id()` and `omap_get_die_rev()`.

## Control Flow
- `omap_check_revision()` reads hardware IDs, stores system serial numbers, performs progressively stricter table matching, then appends the CPU-class bits and logs the result.
- The helper functions contain fallback logic for broken or undocumented register behavior on specific early OMAP variants.

## Dependencies
- Depends on `hardware.h`, `common.h`, and `soc.h` plus low-level OMAP1 register access from `io.c`.
- Used by `omap1_init_early()` in `io.c` to establish CPU identity before later init paths branch on SoC family.

## Integration Points
- The computed `omap_revision` drives `cpu_is_...` style behavior elsewhere in the OMAP1 platform code.
- `omap_rev()` exports the result for wider kernel consumers.

## Risks
- The logic intentionally relies on undocumented or fallback register interpretations for some chips, so support is partly empirical.
- Duplicate or overlapping table entries mean matching order matters.

## Test/Build Signals
- Build signal is successful export of `omap_rev`.
- Runtime signals are the revision banner in boot logs and correct SoC-family branching across the rest of the OMAP1 code.
