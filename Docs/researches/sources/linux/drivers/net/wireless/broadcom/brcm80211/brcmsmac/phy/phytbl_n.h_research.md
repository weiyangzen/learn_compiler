# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy/phytbl_n.h

## Purpose
This header exposes N-PHY table descriptor arrays, descriptor counts, antenna-switch index metadata, and revision-specific noise-variance tables.

## Important APIs/Data Structures
- `ANT_SWCTRL_TBL_REV3_IDX` identifies the antenna switch-control descriptor position for revision-3 volatile table arrays.
- Declares base and volatile descriptor arrays for revision 0.
- Declares base and four volatile descriptor arrays for revision 3.
- Declares descriptor size constants for all revision-0 and revision-3 descriptor arrays.
- Declares exported noise variance tables for revisions 3 and 7.
- Declares base descriptor arrays and size constants for revisions 7 and 16.

## Control Flow
The header has no runtime control flow. It provides extern declarations that N-PHY implementation code uses to select and iterate table descriptors.

## Dependencies
- Includes `<types.h>` for `u32`.
- Includes `phy_int.h` for `struct phytbl_info`.
- Depends on `phytbl_n.c` to define every declared array and size constant.

## Integration Points
- Included by N-PHY code that performs revision-specific table loading.
- Descriptor arrays declared here are backed by the static data and `ARRAY_SIZE()` counts in `phytbl_n.c`.
- Noise variance arrays can be consumed directly when code needs the raw table data instead of a descriptor wrapper.

## Risks
- The header exposes multiple similarly named volatile arrays; caller-side revision or board selection mistakes can still compile cleanly.
- `ANT_SWCTRL_TBL_REV3_IDX` assumes descriptor ordering stays stable in the revision-3 volatile arrays.
- Direct `extern` array declarations do not encode lengths for raw noise variance tables, so users need external knowledge or descriptor metadata.

## Test/Build Signals
- Compile/link validation catches missing or mismatched symbols between this header and `phytbl_n.c`.
- Runtime confidence comes from successful N-PHY initialization and table reload paths for each declared revision family.
