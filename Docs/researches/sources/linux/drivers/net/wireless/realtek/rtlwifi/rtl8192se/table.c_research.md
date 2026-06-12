# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192se/table.c

## Purpose
This file stores RTL8192SE hardware initialization tables: baseband register/value pairs, RF path tables, MAC tables, AGC tables, and antenna-mode transition tables. The data drives PHY/RF setup rather than implementing logic.

## Important APIs/Data Structures
- Exported arrays include `rtl8192sephy_reg_2t2rarray`, `rtl8192sephy_changeto_1t1rarray`, `rtl8192sephy_changeto_1t2rarray`, `rtl8192sephy_reg_array_pg`, `rtl8192seradioa_1t_array`, `rtl8192seradiob_array`, `rtl8192seradiob_gm_array`, `rtl8192semac_2t_array`, and `rtl8192seagctab_array`.
- Length macros in `table.h` define the expected number of `u32` entries for each array.
- The values encode register offsets, masks, RF register addresses, and programmed values consumed by PHY table loaders.

## Control Flow
There is no executable control flow. PHY initialization code iterates these arrays according to the length macros and applies writes through BB/RF/MAC register helpers.

## Dependencies
The file includes only `table.h` for length declarations and type visibility. Its consumers depend on the array layout conventions: pairs for many register tables and triples where masks are present.

## Integration Points
`phy.c` and RF configuration paths consume these arrays when configuring MAC/BB/RF state, changing antenna topology, applying power group settings, and loading AGC calibration. The table data complements EFUSE calibration and runtime TX-power logic in `rf.c`.

## Risks
Array length mismatches or wrong tuple interpretation can make loaders run past entries or skip writes. The data is hardware-revision-specific; edits can break radio bring-up, AGC sensitivity, antenna path behavior, or regulatory power calibration without compiler errors.

## Test/Build Signals
Compile success catches symbol/length mismatches with `table.h`. Runtime signals are successful PHY/RF initialization, stable receive sensitivity, expected antenna configuration, and absence of RF bring-up failures.
