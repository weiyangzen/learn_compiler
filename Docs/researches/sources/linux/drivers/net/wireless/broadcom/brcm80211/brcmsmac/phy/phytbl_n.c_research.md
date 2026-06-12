# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy/phytbl_n.c

## Purpose
This file supplies N-PHY static lookup/calibration tables and exported `phytbl_info` descriptor arrays for multiple PHY revisions.

## Important APIs/Data Structures
- Static table arrays cover frame structure, frame LUT, tone maps, training sequences, interleavers, pilot values, TDI data, channel estimation, MCS, noise variance, estimated/adjusted power, gain control, IQ, LOFT, antenna switch control, and PAPD compensation/calibration data.
- `mimophytbl_info_rev0` and `mimophytbl_info_rev0_volatile` split base revision-0 table loading from volatile power/gain/IQ/LOFT tables.
- `mimophytbl_info_rev3` plus `mimophytbl_info_rev3_volatile*` describe revision-3 base tables and antenna switch-control variants.
- `noise_var_tbl_rev3` and `noise_var_tbl_rev7` are exported directly for users that need the noise-variance data outside descriptor iteration.
- `mimophytbl_info_rev7` reuses many revision-3 tables, swaps in revision-7 tone-map/noise data, and adds PAPD epsilon/scalar tables.
- `mimophytbl_info_rev16` is a smaller descriptor set focused on noise variance and core TX power-control subregions.

## Control Flow
The file contains constant data only. Runtime N-PHY code chooses a descriptor array according to PHY revision and board/antenna-switch needs, then iterates `struct phytbl_info` entries to write backing arrays into hardware table IDs and offsets.

## Dependencies
- Includes `<linux/kernel.h>` for `ARRAY_SIZE()`.
- Includes `<types.h>` for fixed-width aliases.
- Includes `phytbl_n.h`, which depends on `phy_int.h` for `struct phytbl_info`.
- Descriptor table IDs align with constants from `phyreg_n.h`, although this file uses numeric IDs directly in the initializer entries.

## Integration Points
- N-PHY implementation includes `phytbl_n.h` and consumes the exported descriptor arrays during revision-specific PHY initialization.
- Volatile descriptor arrays support reloading antenna switch-control or power/gain-related tables separately from the base table set.
- Core-specific TX power-control tables write to table IDs 26 and 27 at offsets for estimated power, adjusted power, gain control, IQ, LOFT, and PAPD regions.

## Risks
- Large hardware tables are fragile: value, offset, width, or ordering mistakes generally compile but can break radio behavior.
- Many revision-7 and revision-16 descriptors intentionally reuse revision-3 arrays; changing shared tables has cross-revision impact.
- Numeric table IDs inside descriptors make the relationship to `phyreg_n.h` less self-documenting.
- Volatile antenna switch-control variants have identical table id/offset/width but different backing arrays, so selecting the wrong variant can misconfigure RF switching.

## Test/Build Signals
- Compilation validates initializer syntax, `ARRAY_SIZE()` use, and exported symbol definitions.
- Link-time validation checks that declarations in `phytbl_n.h` match the exported descriptor and noise-table symbols.
- Runtime validation requires N-PHY table-load success across rev0, rev3, rev7, and rev16 paths, plus RF behavior checks for noise variance, gain control, antenna switching, and PAPD compensation.
