# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192du/table.c

## Purpose
This file stores generated/static RTL8192DU register programming tables. It contains the raw MAC, BB, RF, AGC, and power-group values consumed by PHY initialization rather than executable logic.

## Important APIs/Data Structures
- Defines `rtl8192du_phy_reg_2tarray`, `rtl8192du_phy_reg_array_pg`, `rtl8192du_radioa_2tarray`, `rtl8192du_radiob_2tarray`, `rtl8192du_radioa_2t_int_paarray`, `rtl8192du_radiob_2t_int_paarray`, `rtl8192du_mac_2tarray`, `rtl8192du_agctab_array`, `rtl8192du_agctab_5garray`, and `rtl8192du_agctab_2garray`.
- Array lengths are declared in `table.h` and must match the initializer sizes.
- Tables are `const u32` sequences arranged as register/value pairs or table-specific tuples expected by `phy.c`.

## Control Flow
There is no runtime control flow in this file. The arrays are walked by PHY configuration routines that interpret adjacent values as addresses, masks, conditions, or register payloads depending on the table.

## Dependencies
- Includes `<linux/types.h>` for `u32`.
- Includes local `table.h` for array length macros and extern declarations.
- Semantic dependencies live in `phy.c`, which decides how to parse each table.

## Integration Points
- `rtl92du_phy_mac_config()` consumes `rtl8192du_mac_2tarray`.
- BB/AGC configuration paths consume `rtl8192du_phy_reg_2tarray`, `rtl8192du_phy_reg_array_pg`, and AGC arrays.
- RF table loading consumes radio A/B arrays, including internal-PA variants selected by chip/package state.

## Risks
- Table content is hardware-specific and opaque; small value changes can break radio bring-up without compiler warnings.
- Length macros in `table.h` must stay synchronized with actual initializers.
- Consumers assume table ordering and grouping, so inserting values without matching parser expectations is unsafe.
- Because values are static constants, runtime validation is limited to initialization success/failure logs.

## Test/Build Signals
- Build signal: array definitions must match the declarations in `table.h`.
- Runtime signals include successful MAC/BB/RF configuration and working associations on both 2.4 GHz and 5 GHz.
- Any table edit should be validated on hardware with cold boot, channel switch, suspend/resume, and calibration paths.
