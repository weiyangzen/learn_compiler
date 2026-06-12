# Research: sources/linux/drivers/net/ethernet/ti/cpsw-common.c

## Purpose
- Provides common TI CPSW/EMAC MAC-address extraction helpers for older TI SoCs whose MAC IDs are stored in control-module syscon registers.
- Exports `ti_cm_get_macid()` for CPSW-family drivers that need a fallback MAC address source.

## Important APIs/Data Structures
- `CTRL_MAC_LO_REG(offset, id)` and `CTRL_MAC_HI_REG(offset, id)` compute per-slave control-module register offsets.
- `davinci_emac_3517_get_macid()` reads and formats MAC addresses for AM3517/DRA7-style register ordering.
- `cpsw_am33xx_cm_get_macid()` reads and formats MAC addresses for AM33xx/AM43/DM8148/DM816-style register ordering.
- `ti_cm_get_macid()` selects the proper helper from machine and device-tree compatibility strings and is exported with `EXPORT_SYMBOL_GPL`.

## Control Flow
- Each helper looks up the `syscon` phandle from the device node, treats a missing syscon as non-fatal success with no MAC update, propagates other lookup errors, reads low/high registers, and fills the six MAC bytes in SoC-specific order.
- `ti_cm_get_macid()` checks compatible strings in priority order: `ti,dm8148`, `ti,am33xx`, `ti,am3517-emac`, `ti,dm816-emac`, `ti,am43`, and `ti,dra7`. If none match, it logs an informational message and returns `-ENOENT`.

## Dependencies
- Includes kernel, module, OF, regmap, and MFD syscon APIs.
- Includes local `cpsw.h` for the exported declaration context used by CPSW drivers.
- Depends on device-tree `syscon` phandles and machine/device compatible strings.

## Integration Points
- Used as a fallback MAC ID reader by TI CPSW/EMAC drivers outside this file.
- Complements newer NUSS-specific efuse MAC reading in `am65-cpsw-nuss.c`, but does not directly depend on AM65 files.

## Risks
- Missing `syscon` returns success without modifying `mac_addr`; callers must validate the resulting address before use.
- Byte ordering differs by SoC helper. Selecting the wrong compatible path would produce a byte-swapped MAC address.
- The helper uses global `of_machine_is_compatible()` checks for several SoCs, so board-level compatible strings influence behavior even when the device node itself is generic.

## Test/Build Signals
- Build signals include successful export of `ti_cm_get_macid()` and resolution by CPSW users.
- Runtime signals include correct syscon lookup, correct register reads, valid non-random MAC addresses on supported SoCs, and `-ENOENT` logging on unsupported machine/device combinations.
