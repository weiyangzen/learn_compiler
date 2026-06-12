# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192se/table.h

## Purpose
This header declares the RTL8192SE initialization table arrays and their exact lengths for PHY, RF, MAC, AGC, and antenna-mode configuration data.

## Important APIs/Data Structures
- Length macros such as `PHY_REG_2T2RARRAYLENGTH`, `RADIOA_1T_ARRAYLENGTH`, `MAC_2T_ARRAYLENGTH`, and `AGCTAB_ARRAYLENGTH` define iteration bounds for table consumers.
- `extern u32` declarations expose the arrays implemented in `table.c`.

## Control Flow
The header has no runtime flow. It supplies compile-time constants and external symbols used by PHY/RF table-loading routines.

## Dependencies
It includes `<linux/types.h>` for `u32`. The declarations depend on `table.c` defining arrays with matching names and lengths.

## Integration Points
PHY initialization code includes this header to select and iterate hardware programming tables for the RTL8192SE chip. The RF setup in `rf.c` indirectly depends on these tables through PHY configuration helpers.

## Risks
Length macros are part of the table ABI. If a macro diverges from the corresponding array initializer, table loaders can miss entries or overrun. The header does not describe tuple width, so consumers must know whether a table uses address/value or address/mask/value records.

## Test/Build Signals
Compile/link success confirms array symbol availability. Runtime validation is successful MAC/BB/RF initialization and no table-loader failures on hardware probe.
