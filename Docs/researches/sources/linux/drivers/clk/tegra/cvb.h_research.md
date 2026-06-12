# Research: sources/linux/drivers/clk/tegra/cvb.h

## Purpose
This header defines the data model for Tegra CVB voltage tables and exposes the helper APIs that translate those tables into OPPs.

## Important APIs/Data Structures
- `struct rail_alignment` describes regulator offset and step in microvolts.
- `struct cvb_coefficients` and `struct cvb_table_freq_entry` define the per-frequency voltage polynomial inputs.
- `struct cvb_cpu_dfll_data` stores extra CPU DFLL tuning register values associated with a table.
- `struct cvb_table` bundles table selectors (`speedo_id`, `process_id`), voltage limits/scales, the fixed-size `entries[MAX_DVFS_FREQS]`, and DFLL metadata.
- Public functions: `tegra_cvb_add_opp_table()` and `tegra_cvb_remove_opp_table()`.

## Control Flow
There is no executable logic in the header. The control-flow contract is that callers allocate or reference one or more `struct cvb_table` objects, pass them to `tegra_cvb_add_opp_table()`, and later use the returned matched table with `tegra_cvb_remove_opp_table()`.

## Dependencies
- `linux/types.h` for `u32` and standard integer types.
- Forward declaration of `struct device` keeps the header light and avoids pulling full device headers into every include site.

## Integration Points
- Included by Tegra DVFS and clock code that owns SoC-specific CVB tables.
- The `cvb_cpu_dfll_data` payload suggests some users need both generic OPP generation and CPU DFLL register programming from the same table selection.
- The fixed `MAX_DVFS_FREQS` layout makes table definitions static and compile-time friendly.

## Risks
- `MAX_DVFS_FREQS` is fixed at 40; overflow is prevented structurally, but larger SoC tables would require ABI-visible header changes.
- `speedo_id` and `process_id` semantics are implicit; users must know that `-1` acts as a wildcard in the implementation.
- The header does not enforce sentinel termination of `entries[]`; users must remember to end with `freq == 0`.

## Test/Build Signals
- This file has no standalone build behavior beyond inclusion by `cvb.c` and its callers.
- The main build signal is that table definitions and callers type-check.
- Runtime correctness depends on hardware-specific table contents rather than header mechanics.
