# Research: sources/linux/drivers/soc/samsung/exynos-asv.h

## Purpose
Defines internal Exynos ASV data structures and helpers shared by ASV core and SoC-specific ASV implementations.

## Important APIs/Data Structures
- `struct asv_limit_entry` stores HPM/IDS limits used for ASV group selection.
- `struct exynos_asv_table` describes a row/column voltage-frequency table.
- `struct exynos_asv_subsys` describes one CPU subsystem's compatibility string, ID, ASV table, and voltage offsets.
- `struct exynos_asv` stores global ASV state, callbacks, group/table selection, SG usage, and DT bin override.
- Inline helpers fetch table entries, OPP voltages, and frequencies.

## Control Flow
The header has no runtime control flow. Inline helpers compute indices into row-major ASV tables; `exynos_asv_init()` is declared for the chipid driver.

## Dependencies
Depends on kernel integer types and forward-declared `struct regmap`. The implementation depends on users providing valid table dimensions and buffers.

## Integration Points
Included by `exynos-asv.c` and SoC-specific ASV files. The declared `exynos_asv_init()` is called from `exynos-chipid.c`.

## Risks
Inline table access has no bounds checking; callers must validate row/column ranges. `group + 1` voltage lookup assumes column 0 is frequency and subsequent columns are voltage groups.

## Test/Build Signals
Compilation of ASV core and SoC-specific ASV data validates structure and helper use. Runtime correctness is reflected in valid OPP voltage adjustments.
