# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192ce/table.c

## Purpose
This file stores static RTL8192CE hardware programming tables. The arrays contain MAC, PHY, AGC, RF path, and power-index page data consumed during hardware initialization and transmit-power setup.

## Important APIs/Data Structures
The exported data arrays are `RTL8192CEPHY_REG_2TARRAY`, `RTL8192CEPHY_REG_1TARRAY`, `RTL8192CEPHY_REG_ARRAY_PG`, `RTL8192CERADIOA_2TARRAY`, `RTL8192CE_RADIOB_2TARRAY`, `RTL8192CE_RADIOA_1TARRAY`, `RTL8192CE_RADIOB_1TARRAY`, `RTL8192CEMAC_2T_ARRAY`, `RTL8192CEAGCTAB_2TARRAY`, and `RTL8192CEAGCTAB_1TARRAY`.

Most arrays are address/value pairs. `RTL8192CEPHY_REG_ARRAY_PG` is a register/mask/data triplet table used to capture per-rate power offsets rather than blindly write all values.

## Control Flow
There is no executable control flow in this file. Runtime loaders in `phy.c` iterate these arrays in fixed strides: MAC and most BB/RF/AGC tables use pairs, while the power-index page table uses triples. Loader choice depends on chip version and RF topology.

## Dependencies
The file includes only `table.h`, which supplies array length macros and extern declarations. The numeric contents depend on hardware register definitions in `reg.h`, but they are stored as raw addresses and values rather than symbolic macros.

## Integration Points
`phy.c` reads these arrays during `rtl92c_phy_mac_config`, `_rtl92ce_phy_config_bb_with_headerfile`, `_rtl92ce_phy_config_bb_with_pgheaderfile`, and `rtl92c_phy_config_rf_with_headerfile`. `hw.c` reaches them indirectly during `rtl92ce_hw_init` through MAC/BB/RF configuration calls.

## Risks
Array lengths in `table.h` must match the actual initializer counts and the loader stride. A single wrong register/value pair can break initialization, calibration, tx power, or RF sensitivity. Because values are raw magic constants, review requires hardware documentation or comparison against known-good vendor tables. The 1T Radio B table has length 1, which is unusual and must be preserved with loader behavior in mind.

## Test/Build Signals
Compilation checks that array sizes match declared lengths. Runtime signals include successful table loading, no BB/RF init failures, working RX/TX sensitivity, correct tx power, and stable operation across 1T/2T chip variants.
