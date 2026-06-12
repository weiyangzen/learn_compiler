# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192cu/table.c

## Purpose
This file stores the static RTL8192CU MAC, PHY, RF, power-group, and AGC register programming tables. These arrays are consumed during hardware initialization and PHY/RF setup.

## Important APIs/Data Structures
The file defines arrays such as `RTL8192CUPHY_REG_2TARRAY`, `RTL8192CUPHY_REG_1TARRAY`, `RTL8192CUPHY_REG_ARRAY_PG`, `RTL8192CURADIOA_2TARRAY`, `RTL8192CU_RADIOB_2TARRAY`, `RTL8192CU_RADIOA_1TARRAY`, `RTL8192CU_RADIOB_1TARRAY`, `RTL8192CUMAC_2T_ARRAY`, `RTL8192CUAGCTAB_2TARRAY`, `RTL8192CUAGCTAB_1TARRAY`, and high-power 1T variants.

## Control Flow
There is no executable control flow. Initialization code chooses the proper array based on RF type and board type, then iterates the arrays as address/value pairs or address/mask/value triples.

## Dependencies
The file includes only `table.h`, which declares array lengths and exports. The semantic dependencies are the PHY, RF, MAC, and AGC table consumers in `hw.c`, `phy.c`, and `rf.c`.

## Integration Points
`hw.c` installs array pointers into `rtlphy->hwparam_tables`. `phy.c` walks MAC, BB, AGC, power-group, and RF arrays during configuration. `rf.c` indirectly uses RF tables through `rtl92cu_phy_config_rf_with_headerfile`.

## Risks
Array length macros must exactly match initializer element counts and expected stride. Incorrect register values can prevent hardware bring-up, corrupt calibration, or violate power behavior. High-power arrays must only be selected for matching board types.

## Test/Build Signals
Compile-time array bounds check the length macros syntactically. Runtime signals include successful PHY/MAC/RF configuration, stable RF calibration, correct TX power offsets, and functional traffic on both 1T and 2T devices.
